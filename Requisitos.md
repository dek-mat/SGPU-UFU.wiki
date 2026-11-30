# Requisitos do Sistema

Esta seção apresenta as **Histórias de Usuário e Histórias Técnicas** cadastradas no backlog do projeto (Jira), o **status de entrega** de cada uma ao final das sprints e os **Requisitos Não-Funcionais** atendidos pela arquitetura e implementação do **SGPU-UFU**.

---

## 1. Resumo das Histórias e Status de Entrega

Ao todo, o projeto contou com **12 histórias** (6 histórias de usuário voltadas às funcionalidades finais e 6 histórias técnicas voltadas à estruturação, backend, banco de dados e integração), desmembradas em **29 subtarefas**. Todas as histórias planejadas foram implementadas e entregues.

| ID Jira | Tipo | História | Subtarefas Vinculadas | Status |
| :--- | :--- | :--- | :--- | :--- |
| **SCRUM-5** | Técnica / Setup | Ajustes iniciais do projeto | SCRUM-6, SCRUM-7, SCRUM-8, SCRUM-9 | **Entregue** |
| **SCRUM-10** | Usuário | Como usuário, quero consultar um bem por código de barra ou nº patrimonial. | SCRUM-16, SCRUM-17, SCRUM-18, SCRUM-19 | **Entregue** |
| **SCRUM-11** | Usuário | Como usuário, quero consultar um pedido de transferência por seu devido número T.B.P. | SCRUM-20, SCRUM-21 | **Entregue** |
| **SCRUM-12** | Usuário | Como usuário, quero consultar um pedido de manutenção por seu devido número P.S.M. | SCRUM-22, SCRUM-23 | **Entregue** |
| **SCRUM-13** | Usuário | Como usuário, quero acessar um formulário para solicitar manutenção. | SCRUM-24, SCRUM-25 | **Entregue** |
| **SCRUM-14** | Usuário | Como usuário, quero um formulário para transferência de bem. | SCRUM-26, SCRUM-28 | **Entregue** |
| **SCRUM-15** | Usuário | Como usuário, quero um formulário para registrar a baixa de um equipamento. | SCRUM-27, SCRUM-29 | **Entregue** |
| **SCRUM-30** | Técnica / Dev | Como dev, quero estruturar e organizar o backend. | SCRUM-35, SCRUM-36 | **Entregue** |
| **SCRUM-31** | Técnica / Dev | Como dev, quero configurar o Express e o Node.js. | SCRUM-37, SCRUM-38, SCRUM-39 | **Entregue** |
| **SCRUM-32** | Técnica / Dev | Como dev, quero realizar a validação dos dados e tratamento dos erros. | SCRUM-42, SCRUM-43 | **Entregue** |
| **SCRUM-33** | Técnica / Dev | Como dev, quero integrar ao frontend. | SCRUM-44 | **Entregue** |
| **SCRUM-45** | Técnica / Dev | Integração do banco de dados ao sistema. | SCRUM-46, SCRUM-47, SCRUM-48 | **Entregue** |

---

## 2. Detalhamento das Histórias do Projeto

### Histórias de Usuário (Funcionalidades)

* **SCRUM-10 — Consulta de bem por código de barra ou nº patrimonial**
  * **Descrição:** Como usuário, quero consultar um bem por código de barra ou nº patrimonial.
  * **Subtarefas:**
    * `SCRUM-16`: Implementar uma barra de pesquisa.
    * `SCRUM-17`: Implementar um visor para exibir os detalhes dos itens pesquisados.
    * `SCRUM-18`: Implementar uma tabela de histórico de manutenção do item pesquisado.
    * `SCRUM-19`: Implementar uma tabela de histórico de transferências do item pesquisado.
  * **Entrega:** **Entregue** (`index.html`, `index.js` e rotas `GET /api/patrimonio/numero/:nPatrimonial` e `GET /api/patrimonio/barra/:cBarra`).

* **SCRUM-11 — Consulta de pedido de transferência (T.B.P.)**
  * **Descrição:** Como usuário, quero consultar um pedido de transferência por seu devido número T.B.P.
  * **Subtarefas:**
    * `SCRUM-20`: Implementar uma barra de pesquisa.
    * `SCRUM-21`: Implementar uma tabela para visualizar as informações do T.B.P. pesquisado.
  * **Entrega:** **Entregue** (`tbp.html`, `tbp.js` e rotas `GET /api/tbp` e `GET /api/tbp/:nTBP`).

* **SCRUM-12 — Consulta de pedido de manutenção (P.S.M.)**
  * **Descrição:** Como usuário, quero consultar um pedido de manutenção por seu devido número P.S.M.
  * **Subtarefas:**
    * `SCRUM-22`: Implementar uma barra de pesquisa.
    * `SCRUM-23`: Implementar uma tabela para visualizar as informações do P.S.M. pesquisado.
  * **Entrega:** **Entregue** (`sme.html`, `sme.js` e rotas `GET /api/manutencao` e `GET /api/manutencao/:nPSM`).

* **SCRUM-13 — Formulário para solicitação de manutenção (P.S.M.)**
  * **Descrição:** Como usuário, quero acessar um formulário para solicitar manutenção.
  * **Subtarefas:**
    * `SCRUM-24`: Implementar a tela de formulário de manutenção (HTML + CSS).
    * `SCRUM-25`: Implementar um script básico de funcionamento (JavaScript).
  * **Entrega:** **Entregue** (`manutencao.html`, `manutencao.js` e rota `POST /api/manutencao`, incluindo preenchimento automático dos dados do equipamento ao informar o nº patrimonial ou código de barras).

* **SCRUM-14 — Formulário para transferência de bem patrimonial (T.B.P.)**
  * **Descrição:** Como usuário, quero um formulário para transferência de bem.
  * **Subtarefas:**
    * `SCRUM-26`: Implementar a tela de formulário de transferência (HTML + CSS).
    * `SCRUM-28`: Implementar um script básico de funcionamento (JavaScript).
  * **Entrega:** **Entregue** (`transferencia.html`, `transferencia.js` e rota `POST /api/tbp`).

* **SCRUM-15 — Formulário para registro de baixa de equipamento**
  * **Descrição:** Como usuário, quero um formulário para registrar a baixa de um equipamento.
  * **Subtarefas:**
    * `SCRUM-27`: Implementar a tela de formulário de baixa (HTML + CSS).
    * `SCRUM-29`: Implementar um script básico de funcionamento (JavaScript).
  * **Entrega:** **Entregue** (`baixa.html`, `baixa.js` e rota `POST /api/tbp` com `tipo: "Baixa"`, destino fixo para a DICDE e trava de Centro de Custo único).

---

### Histórias Técnicas e de Infraestrutura

* **SCRUM-5 — Ajustes iniciais do projeto**
  * **Subtarefas:** `SCRUM-6` (Criação do repositório no GitHub), `SCRUM-7` (Definição da linguagem e tecnologias), `SCRUM-8` (Definição final do que vai ser o sistema) e `SCRUM-9` (Escrita e organização das histórias no backlog).
  * **Entrega:** **Entregue**.

* **SCRUM-30 — Estruturação e organização do backend**
  * **Descrição:** Como dev, quero estruturar e organizar o backend.
  * **Subtarefas:** `SCRUM-35` (Organização de pastas e módulos) e `SCRUM-36` (Separação de responsabilidades entre `server.js`, `database.js` e arquivos estáticos do frontend).
  * **Entrega:** **Entregue**.

* **SCRUM-31 — Configuração do Express e Node.js**
  * **Descrição:** Como dev, quero configurar o Express e o Node.js.
  * **Subtarefas:** `SCRUM-37` (Configuração do `server.js`), `SCRUM-38` (Roteamento REST) e `SCRUM-39` (Tratamento das requisições JSON e arquivos estáticos).
  * **Entrega:** **Entregue**.

* **SCRUM-32 — Validação de dados e tratamento de erros**
  * **Descrição:** Como dev, quero realizar a validação dos dados e tratamento dos erros.
  * **Subtarefas:** `SCRUM-42` (Validação de entrada, campos obrigatórios e dados inválidos) e `SCRUM-43` (Erros HTTP `400`/`404`/`500`, mensagens apropriadas e tratamento de exceções).
  * **Entrega:** **Entregue**.

* **SCRUM-33 — Integração do backend com o frontend**
  * **Descrição:** Como dev, quero integrar ao frontend.
  * **Subtarefas:** `SCRUM-44` (Respostas consistentes em JSON consumidas via `fetch` nas páginas do sistema).
  * **Entrega:** **Entregue**.

* **SCRUM-45 — Integração do banco de dados ao sistema**
  * **Descrição:** Integração do banco de dados relacional SQLite ao sistema.
  * **Subtarefas:** `SCRUM-46` (Modelar/Implementar o banco de dados em `database.js`), `SCRUM-47` (Popular as tabelas com registros iniciais e de teste) e `SCRUM-48` (Integrar as consultas SQL ao backend).
  * **Entrega:** **Entregue**.

---

## 3. Requisitos Não-Funcionais (RNF)

* **RNF01 — Arquitetura Cliente-Servidor e API REST:** A comunicação entre a interface web e o servidor deve ocorrer de forma assíncrona via protocolo HTTP utilizando troca de mensagens em formato JSON e códigos de status padronizados (`200`, `201`, `400`, `404`, `500`).
* **RNF02 — Integridade Referencial e Atomicidade de Dados:** O banco de dados SQLite (`sgpu_ufu.db`) deve manter a verificação de chaves estrangeiras ativa (`PRAGMA foreign_keys = ON`), restrições de unicidade (`cBarra UNIQUE`) e operações transacionais (`BEGIN TRANSACTION`, `COMMIT` e `ROLLBACK`) no registro de T.B.P.s para impedir gravações parciais entre as tabelas `tbp` e `tbp_patrimonio`.
* **RNF03 — Padronização Visual e Usabilidade:** Todas as telas devem seguir a identidade visual institucional da UFU (`#3b3174`), com folhas de estilo reutilizáveis (`style.css`, `formularios.css`, `tabela.css`), tabelas com rolagem horizontal (`overflow-x: auto`), preenchimento automático de dados patrimoniais nos formulários e opção direta de impressão de comprovantes (`window.print()`).
* **RNF04 — Validação em Duas Camadas e Regras de Negócio:** O sistema deve validar campos obrigatórios e tipos numéricos tanto no navegador (HTML5/JavaScript) quanto no servidor (Express), além de impedir a inclusão duplicada de um mesmo bem na lista e bloquear a mistura de bens de Centros de Custo diferentes em uma mesma T.B.P. de baixa.
* **RNF05 — Portabilidade e Implantação Simplificada:** Por utilizar Node.js e banco de dados embarcado SQLite em arquivo local único (`sgpu_ufu.db`), a aplicação deve ser executável em qualquer estação de trabalho sem depender de servidores externos de banco de dados.