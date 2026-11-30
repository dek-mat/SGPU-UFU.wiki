# Análise e Projeto do Software

Esta seção detalha a arquitetura do **SGPU-UFU**, a infraestrutura de implantação, o fluxo de comunicação entre camadas, a decomposição modular de componentes, a modelagem UML das entidades de domínio, o esquema relacional do banco de dados, a evolução das interfaces e as propriedades de projeto aplicadas no código-fonte.

---

## 1. Projeto Arquitetural

### 1.1. Estilo e Visão Arquitetural

O **SGPU-UFU** foi estruturado segundo o padrão arquitetural **Cliente-Servidor em Três Camadas (*3-Tier Architecture*)**, adotando o estilo **REST (*Representational State Transfer*)** com troca de mensagens padronizadas em **JSON** sobre o protocolo **HTTP**:

1. **Camada de Apresentação (*Frontend*):** Executada no navegador web do cliente, construída com **HTML5**, **CSS3** e **JavaScript (ES6+)**. Responsável pela renderização das interfaces de consulta e formulários, validação preventiva no lado do cliente, manipulação dinâmica do DOM e comunicação assíncrona com o servidor por meio da `Fetch API`.
2. **Camada de Aplicação e Regras de Negócio (*Backend*):** Implementada sobre o ambiente de execução **Node.js** utilizando o framework **Express (`v5.3.0`)** no arquivo `server.js` (porta `3000`). Atua como ponto central de roteamento da API REST, entrega de arquivos estáticos (`express.static`), validação de parâmetros e payloads, tratamento uniforme de exceções HTTP (`200`, `201`, `400`, `404`, `500`) e controle de transações.
3. **Camada de Persistência (*Dados*):** Baseada no SGBD relacional embarcado **SQLite3 (`v6.0.1`)**, encapsulado no módulo `database.js` e persistido no arquivo local `sgpu_ufu.db`. Garante integridade referencial ativa (`PRAGMA foreign_keys = ON`), unicidade de identificadores e durabilidade das operações.

### 1.2. Diagrama de Arquitetura Lógica

```mermaid
flowchart TB
    subgraph Client["Camada de Apresentação (Navegador Web)"]
        direction LR
        Pages["Páginas HTML5 + CSS3<br/>(index, sme, manutencao, tbp, transferencia, baixa)"]
        Controllers["Scripts Controladores JS<br/>(Validação Client-Side & Fetch API)"]
        Pages <--> Controllers
    end

    subgraph Server["Camada de Aplicação (Node.js + Express - Porta 3000)"]
        direction TB
        StaticMW["Middleware de Arquivos Estáticos<br/>express.static('public')"]
        JsonMW["Middleware de Parsing<br/>express.json()"]
        ApiRouter["Roteador RESTful (/api/*)<br/>Patrimônio | Manutenção (P.S.M.) | Movimentação (T.B.P.)"]
        BizLogic["Regras de Negócio & Controle Transacional<br/>(Validação de Tipos, Regras de Baixa, ACID)"]
        ErrorMW["Tratamento de Rotas Inexistentes (404) & Exceções (500)"]

        JsonMW --> ApiRouter
        ApiRouter <--> BizLogic
        ApiRouter --> ErrorMW
    end

    subgraph Persistence["Camada de Persistência (SQLite3)"]
        direction LR
        DBModule["Módulo de Acesso a Dados<br/>(database.js / sqlite3)"]
        DBFile[("Banco Relacional<br/>sgpu_ufu.db")]
        DBModule <--> DBFile
    end

    Pages <-- "HTTP GET (HTML, CSS, JS, Imagens)" --> StaticMW
    Controllers <-- "HTTP REST (JSON Request / Response)" --> JsonMW
    BizLogic <-- "SQL Parametrizado & Transações" --> DBModule
```

### 1.3. Diagrama de Implantação (*Deployment*)

Como o sistema utiliza banco de dados embarcado em arquivo único e servidor web em Node.js, sua implantação dispensa servidores externos de banco de dados, operando de forma autocontida na estação de trabalho ou servidor departamental:

```mermaid
flowchart LR
    subgraph EstacaoCliente["Estação do Usuário"]
        Browser["Navegador Web<br/>(HTML5 / CSS3 / JS)"]
    end

    subgraph ServidorAplicacao["Host da Aplicação (localhost:3000)"]
        subgraph NodeEnv["Node.js Runtime"]
            ExpressApp["server.js<br/>(Servidor HTTP & API REST)"]
            DBDriver["database.js<br/>(Driver sqlite3)"]
            StaticDir["public/<br/>(HTML, CSS, JS, Assets)"]
        end
        SQLiteStorage[("sgpu_ufu.db<br/>(Arquivo SQLite Local)")]
    end

    Browser <-- "HTTP / TCP (Porta 3000)" --> ExpressApp
    ExpressApp --> StaticDir
    ExpressApp --> DBDriver
    DBDriver <-- "I/O Sistema de Arquivos" --> SQLiteStorage
```

### 1.4. Fluxo de Comunicação (Diagrama de Sequência)

O diagrama abaixo ilustra dois fluxos críticos do sistema: (1) a **consulta agregada de patrimônio**, em que uma única requisição retorna os dados do bem e seus históricos completos, e (2) o **registro transacional de T.B.P.**, garantindo consistência entre a solicitação e os bens vinculados.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as Frontend
    participant S as Servidor
    participant D as BancoSQLite

    Note over U,D: Fluxo 1 - Consulta Unificada de Patrimonio
    U->>F: Informa N Patrimonial ou Cod de Barras
    F->>S: GET /api/patrimonio/numero/:nPatrimonial
    S->>D: SELECT * FROM patrimonio WHERE nPatrimonial = ?
    D-->>S: Dados do patrimonio
    S->>D: SELECT * FROM psm WHERE nPatrimonial = ?
    D-->>S: Lista de manutencoes (P.S.M.)
    S->>D: SELECT t.* FROM tbp JOIN tbp_patrimonio WHERE nPatrimonial = ?
    D-->>S: Lista de transferencias e baixas (T.B.P.)
    S-->>F: HTTP 200 JSON (patrimonio, manutencoes, transferencias)
    F-->>U: Renderiza ficha detalhada e tabelas de historico

    Note over U,D: Fluxo 2 - Registro Transacional de Transferencia ou Baixa
    U->>F: Preenche formulario, adiciona N bens e clica em Salvar
    F->>S: POST /api/tbp (JSON com dados + lista de bens)
    S->>D: BEGIN TRANSACTION
    S->>D: INSERT INTO tbp (...)
    D-->>S: Retorna nTBP gerado (lastID)
    loop Para cada bem na lista
        S->>D: INSERT INTO tbp_patrimonio (nTBP, nPatrimonial)
    end
    alt Sucesso em todas as insercoes
        S->>D: COMMIT
        S-->>F: HTTP 201 JSON (mensagem, nTBP)
        F-->>U: Atualiza cabecalho com T.B.P. e exibe confirmacao
    else Falha de integridade ou banco
        S->>D: ROLLBACK
        S-->>F: HTTP 500 JSON (mensagem de erro)
        F-->>U: Exibe alerta de erro sem gravar dados parciais
    end
```

### 1.5. Especificação da API REST

| Método | Rota | Parâmetros / Corpo | Responsabilidade | Status HTTP |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/patrimonio/numero/:nPatrimonial` | `:nPatrimonial` (inteiro na URL) | Valida identificador numérico, busca o patrimônio e agrega históricos de `psm` e `tbp`. | `200`, `400`, `404`, `500` |
| `GET` | `/api/patrimonio/barra/:cBarra` | `:cBarra` (string na URL) | Busca o patrimônio pelo código de barras único e agrega históricos de `psm` e `tbp`. | `200`, `404`, `500` |
| `GET` | `/api/manutencao` | — | Lista todas as solicitações P.S.M. com `LEFT JOIN` em `patrimonio` para exibir a descrição do bem. | `200`, `500` |
| `GET` | `/api/manutencao/:nPSM` | `:nPSM` (inteiro na URL) | Busca uma ordem de manutenção específica pelo número P.S.M. | `200`, `400`, `404`, `500` |
| `POST` | `/api/manutencao` | JSON com dados do solicitante, bem, defeito e coleta/entrega | Valida campos obrigatórios e número patrimonial, registra P.S.M. com data atual e status `Aberto`. | `201`, `400`, `500` |
| `GET` | `/api/tbp` | — | Lista todas as T.B.P.s (Transferências e Baixas) agrupando os bens vinculados via `GROUP_CONCAT`. | `200`, `500` |
| `GET` | `/api/tbp/:nTBP` | `:nTBP` (inteiro na URL) | Busca uma T.B.P. específica com seus respectivos bens patrimoniais agrupados. | `200`, `400`, `404`, `500` |
| `POST` | `/api/tbp` | JSON com metadados da T.B.P. e array `bens[]` | Inicia transação SQL, insere o cabeçalho em `tbp` e vincula todos os bens em `tbp_patrimonio`. | `201`, `400`, `500` |

---

## 2. Projeto de Componentes e Modelagem UML

### 2.1. Decomposição Modular e Diagrama de Componentes

A base de código foi organizada em módulos funcionais bem delimitados, separando apresentação, comportamento de tela, roteamento de serviços e persistência:

* **Módulo de Consulta Central (`index.html`, `index.js`):** Tela inicial do SGPU-UFU. Permite consultas por código de barras ou número patrimonial, exibe todos os atributos administrativos do bem (empresa, status ativo/baixado, data de aquisição, centro de custo, lotação, diretor/chefe, responsável, co-responsável, usuário e localização) e renderiza as tabelas históricas com opção de impressão (`window.print()`).
* **Módulo de Manutenção — SME (`sme.html`, `sme.js`, `manutencao.html`, `manutencao.js`):** Gerencia o ciclo de Pedidos de Serviço à Manutenção (P.S.M.). A tela de consulta (`sme.html`) carrega automaticamente todos os chamados ao abrir (`DOMContentLoaded`) e permite filtro por ID. O formulário (`manutencao.html`) possui busca reativa no evento `change` dos campos `nPatrimonial` e `codBarra`, preenchendo automaticamente os campos somente leitura (`descricao`, `lotacao`, `centroCustoEquipamento`).
* **Módulo de Transferência e Baixa — TBP (`tbp.html`, `tbp.js`, `transferencia.html`, `transferencia.js`, `baixa.html`, `baixa.js`):** Controla as movimentações patrimoniais. Permite montar dinamicamente uma lista de bens na interface antes do envio, bloqueia adição duplicada do mesmo patrimônio e, no fluxo de baixa (`baixa.js`), fixa o destino para a **DICDE** (*Depósito de Itens Usados*) impondo a regra de Centro de Custo único.
* **Módulo de Folhas de Estilo (`style.css`, `formularios.css`, `tabela.css`):** Define a identidade visual institucional da UFU (`#3b3174`), containers centralizados, estilização de inputs e tabelas responsivas com rolagem horizontal.
* **Módulo Servidor REST (`server.js`) e Módulo de Dados (`database.js`):** Centralizam a lógica de API, integridade transacional e definição do esquema relacional SQLite.

```mermaid
flowchart LR
    subgraph PacoteFrontend["Frontend (Interface Gráfica)"]
        C1["ConsultaPatrimonio<br/>(index.html, index.js)"]
        C2["ModuloManutencao<br/>(sme.html/js, manutencao.html/js)"]
        C3["ModuloMovimentacao<br/>(tbp.html/js, transferencia.html/js, baixa.html/js)"]
        C4["FolhasDeEstilo<br/>(style.css, formularios.css, tabela.css)"]

        C1 --> C4
        C2 --> C4
        C3 --> C4
    end

    subgraph PacoteBackend["Backend (Node.js / Express)"]
        C5["ApiController<br/>(server.js)"]
        C6["DatabaseContext<br/>(database.js)"]
        C5 --> C6
    end

    DB[("sgpu_ufu.db")]

    C1 -- "HTTP / JSON" --> C5
    C2 -- "HTTP / JSON" --> C5
    C3 -- "HTTP / JSON" --> C5
    C6 -- "SQLite Driver" --> DB
```

### 2.2. Diagrama UML de Classes (Domínio e Relacionamentos)

O modelo de domínio representa as três entidades centrais da gestão patrimonial da UFU (`Patrimonio`, `PSM` e `TBP`) e a classe associativa (`TBPPatrimonio`) necessária para suportar transferências e baixas em lote (múltiplos bens por guia T.B.P.):

```mermaid
classDiagram
    class Patrimonio {
        +int nPatrimonial
        +string cBarra
        +string descricao
        +string empresa
        +boolean statusP
        +string dataAquisicao
        +string centroCusto
        +string lotacao
        +string diretorChefe
        +string telefone
        +string responsavel
        +string coResponsavel
        +string usuarioPatrimonio
        +string localizacao
        +buscarPorNumero(nPatrimonial) Patrimonio
        +buscarPorCodigoBarra(cBarra) Patrimonio
    }

    class PSM {
        +int nPSM
        +string solicitante
        +string centroCusto
        +string telefone
        +int nPatrimonial
        +string cBarra
        +string acessoriosInsumos
        +string pedidoDefeito
        +string dataAbertura
        +string horarioColeta
        +string localColeta
        +string localEntrega
        +string contato
        +string telefoneContato
        +string observacoes
        +string resultados
        +string statusPSM
        +float valorTotal
        +abrirSolicitacao() int
        +listarTodas() PSM[]
        +buscarPorNumero(nPSM) PSM
    }

    class TBP {
        +int nTBP
        +string tipo
        +string solicitante
        +string centroCusto
        +string telefone
        +string motivoTransferencia
        +string novoCentroCusto
        +string novoLocal
        +string responsavel
        +string coResponsavel
        +string dataSolicitacao
        +string dataConclusao
        +string statusTBP
        +registrarMovimentacao(bens) int
        +listarTodas() TBP[]
        +buscarPorNumero(nTBP) TBP
    }

    class TBPPatrimonio {
        +int nTBP
        +int nPatrimonial
        +vincularBem(nTBP, nPatrimonial) void
    }

    Patrimonio "1" -- "0..*" PSM : gera ordens de servico
    TBP "1" *-- "1..*" TBPPatrimonio : compoe
    Patrimonio "1" -- "0..*" TBPPatrimonio : participa de
```

### 2.3. Modelo Entidade-Relacionamento (Esquema SQLite3)

No banco de dados `sgpu_ufu.db`, a cardinalidade **N:N** entre `tbp` e `patrimonio` foi resolvida por meio da tabela associativa `tbp_patrimonio` com chave primária composta `(nTBP, nPatrimonial)` e políticas explícitas de integridade referencial:

* **`ON DELETE CASCADE` em `nTBP`:** Caso uma solicitação T.B.P. seja removida, seus vínculos na tabela associativa são limpos automaticamente.
* **`ON DELETE RESTRICT` em `nPatrimonial`:** Impede que um bem patrimonial seja excluído do cadastro principal enquanto possuir histórico de movimentação vinculado, preservando a rastreabilidade administrativa.

```mermaid
erDiagram
    PATRIMONIO {
        INTEGER nPatrimonial PK
        TEXT cBarra UK
        TEXT descricao
        TEXT empresa
        BOOLEAN statusP
        TEXT dataAquisicao
        TEXT centroCusto
        TEXT lotacao
        TEXT diretorChefe
        TEXT telefone
        TEXT responsavel
        TEXT coResponsavel
        TEXT usuarioPatrimonio
        TEXT localizacao
    }

    PSM {
        INTEGER nPSM PK
        TEXT solicitante
        TEXT centroCusto
        TEXT telefone
        INTEGER nPatrimonial FK
        TEXT cBarra
        TEXT acessoriosInsumos
        TEXT pedidoDefeito
        TEXT dataAbertura
        TEXT horarioColeta
        TEXT localColeta
        TEXT localEntrega
        TEXT contato
        TEXT telefoneContato
        TEXT observacoes
        TEXT resultados
        TEXT statusPSM
        REAL valorTotal
    }

    TBP {
        INTEGER nTBP PK
        TEXT tipo
        TEXT solicitante
        TEXT centroCusto
        TEXT telefone
        TEXT motivoTransferencia
        TEXT novoCentroCusto
        TEXT novoLocal
        TEXT responsavel
        TEXT coResponsavel
        TEXT dataSolicitacao
        TEXT dataConclusao
        TEXT statusTBP
    }

    TBP_PATRIMONIO {
        INTEGER nTBP PK, FK
        INTEGER nPatrimonial PK, FK
    }

    PATRIMONIO ||--o{ PSM : "referencia"
    TBP ||--|{ TBP_PATRIMONIO : "possui"
    PATRIMONIO ||--o{ TBP_PATRIMONIO : "vinculado_em"
```

---

## 3. Evolução de Interface e Estruturação Visual (*Sketches* / Prototipação)

Durante as **Sprints 1 e 2**, antes da integração completa com o servidor Node.js e o banco SQLite, as interfaces foram concebidas diretamente como **protótipos estruturais em HTML5/CSS3**, espelhando os formulários físicos e telas institucionais utilizados na rotina de patrimônio da UFU:

* **Padronização de Layout Institucional:** Definiu-se uma estrutura comum a todas as páginas composta por cabeçalho (`<header>`) com o brasão da UFU (`ufu.png`), título do módulo, barra de navegação principal (`#3b3174`), container central delimitado (`<main>` com borda sólida de `2px` e cantos arredondados) e rodapé institucional (`<footer>`).
* **Prototipação de Tabelas Dinâmicas com Dados de Referência:** Nas telas de Transferência (`transferencia.html`) e Baixa (`baixa.html`), a tabela `#bens` foi inicialmente prototipada com um registro real de exemplo (`708542 — CONDICIONADOR DE AR TIPO SPLIT HI WALL 12.000 BTUS — FAGEN`) para validar o alinhamento das colunas e o comportamento responsivo (`overflow-x: auto`). Na Sprint 3, com a ativação dos scripts `transferencia.js` e `baixa.js`, essa linha estática passou a ser limpa dinamicamente na inicialização (`tbodyBens.innerHTML = ''`) e substituída pelas consultas reais à API.
* **Espelhamento de Fluxo Administrativo:** Nos formulários de T.B.P., incluiu-se a tabela de **Confirmações T.B.P.** (*Diretor/Chefe* e *Responsável Dipat*) e os avisos visuais de regra de negócio, reproduzindo fielmente o fluxo de assinaturas e validações exigido pela universidade.

---

## 4. Propriedades de Projeto e Decisões de Engenharia

Abaixo estão as principais propriedades de qualidade e decisões de projeto incorporadas à implementação do **SGPU-UFU**, acompanhadas de evidências no código-fonte:

### 4.1. Atomicidade e Consistência Transacional (ACID)
O cadastro de uma solicitação T.B.P. exige escrita em duas tabelas (`tbp` e `tbp_patrimonio`). Para evitar estados inconsistentes caso ocorra erro ao vincular um dos itens, o endpoint `POST /api/tbp` encapsula toda a operação em uma transação SQL explícita com `BEGIN TRANSACTION`, `COMMIT` e `ROLLBACK`:

```javascript
// server.js — Controle transacional atômico na criação de T.B.P.
db.serialize(() => {
    db.run('BEGIN TRANSACTION;');

    db.run(sqlTBP, [
        tipo, solicitante, centroCusto, telefone, motivoTransferencia,
        novoCentroCusto, novoLocal, responsavel, coResponsavel,
        dataSolicitacao, statusTBP
    ], function (err) {
        if (err) {
            db.run('ROLLBACK;');
            return res.status(500).json({ mensagem: 'Erro ao criar TBP: ' + err.message });
        }

        const nTBP = this.lastID;
        const stmt = db.prepare(`INSERT INTO tbp_patrimonio (nTBP, nPatrimonial) VALUES (?, ?)`);
        // Executa inserções em lote e aplica COMMIT somente se não houver falhas
    });
});
```

### 4.2. Generalização e Reuso entre Transferência e Baixa
Em vez de duplicar tabelas no banco de dados e endpoints no backend para os processos de **Transferência** e **Baixa**, adotou-se uma abstração unificada na entidade `TBP` (diferenciada pelo campo `tipo`), especializando no cliente (`baixa.js`) apenas o destino fixo para a **DICDE** e a restrição de Centro de Custo único:

```javascript
// baixa.js — Especialização da regra de negócio de Centro de Custo único
const primeiraCelulaCC = tbodyBens.querySelector('.centro-custo-celula');
if (primeiraCelulaCC && primeiraCelulaCC.textContent !== patrimonio.centroCusto) {
    alert(`Só é possível selecionar bens de um mesmo Centro de Custo (${primeiraCelulaCC.textContent}).`);
    return;
}
```

### 4.3. Agregação de Consultas e Prevenção de Gargalo *N+1*
Na tela inicial (`index.js`), ao pesquisar um bem, o usuário precisa visualizar simultaneamente os dados cadastrais, o histórico de manutenções e o histórico de movimentações. Em vez de obrigar o navegador a disparar três requisições HTTP separadas, o backend agrega os resultados em uma única resposta JSON (`responderComHistoricos`) e utiliza `GROUP_CONCAT` na listagem de T.B.P.s:

```javascript
// server.js — Agregação de itens vinculados em uma única consulta SQL
const sql = `
    SELECT t.*, GROUP_CONCAT(tp.nPatrimonial, ', ') AS itens
    FROM tbp t
    LEFT JOIN tbp_patrimonio tp ON t.nTBP = tp.nTBP
    GROUP BY t.nTBP
    ORDER BY t.nTBP DESC
`;
```

### 4.4. Validação Defensiva em Duas Camadas e Proteção contra SQL Injection
Todas as entradas críticas são validadas tanto na interface (atributos `required`, verificação de lista vazia e bloqueio de duplicidade na tabela DOM) quanto no servidor (checagem de campos obrigatórios, validação numérica com `isNaN(Number(...))` e uso exclusivo de *prepared statements* com placeholders `?` em todas as queries SQL).

### 4.5. Baixo Acoplamento e Coesão Modular
* **Isolamento de Persistência:** O arquivo `database.js` concentra a conexão, ativação de chaves estrangeiras (`PRAGMA foreign_keys = ON`) e criação idempotente das tabelas (`CREATE TABLE IF NOT EXISTS`), permitindo que `server.js` foque apenas no protocolo HTTP e regras de negócio.
* **Reuso de Apresentação:** As regras de CSS foram divididas em `style.css` (estrutura global e paleta institucional), `formularios.css` (inputs, textareas e selects) e `tabela.css` (grids de dados), eliminando duplicação de código visual entre as seis telas.