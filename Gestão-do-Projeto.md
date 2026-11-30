# Gestão do Projeto

Esta seção detalha a metodologia ágil aplicada no desenvolvimento do **SGPU-UFU**, a divisão de papéis, os indicadores quantitativos extraídos do Jira, a análise de transbordos e a evolução entre o backlog inicial e o backlog final.

---

## 1. Metodologia de Desenvolvimento

O desenvolvimento do **SGPU-UFU** seguiu a metodologia ágil **Scrum**, adaptada ao cronograma acadêmico da disciplina *Processo de Desenvolvimento de Software*[cite: 22]. O projeto foi conduzido em ciclos iterativos e incrementais compostos por **4 Sprints**, utilizando o **Jira** para gerenciamento do Product Backlog, Sprint Backlogs, estimativas em pontos e acompanhamento do Scrum Board, além do **GitHub** para versionamento de código e documentação técnica[cite: 26, 27].

### Cerimônias e Marcos Executados

| Data | Cerimônia / Marco | Entregável | Principais Atividades Realizadas |
| :--- | :--- | :---: | :--- |
| **16/10 a 26/10** | Definição do Tema e Workshop de Requisitos (Kick-off) | `[EInicial]` | Definição do escopo do SGPU-UFU, alinhamento de requisitos com a professora (cliente), criação do projeto no Jira e cadastro inicial[cite: 22, 23]. |
| **28/10 a 02/11** | **Sprint 1** — Setup e Prototipação de Consultas | `[E1]` | Criação do repositório no GitHub, definição da stack (HTML, CSS, JS, Node.js, Express, SQLite3), organização do backlog (`SCRUM-5`) e interfaces iniciais de consulta (`SCRUM-10`, `SCRUM-11`, `SCRUM-12`)[cite: 23, 28]. |
| **03/11 a 12/11** | **Sprint 2** — Planning (`03/11`), Execução e Review (`12/11`) | `[E2-Planning]`<br>`[E2-Review]` | Quebra de histórias em subtarefas e estimativas em pontos. Criação dos formulários e scripts de manutenção (`SCRUM-13`), transferência (`SCRUM-14`) e baixa (`SCRUM-15`)[cite: 23, 24]. |
| **13/11 a 23/11** | **Sprint 3** — Planning (`13/11`), Execução e Review (`23/11`) | `[E3-Planning]`<br>`[E3-Review]` | Estruturação do servidor Node.js/Express (`SCRUM-30`, `SCRUM-31`), modelagem e carga inicial do banco SQLite (`SCRUM-45`) e integração inicial com o frontend (`SCRUM-33`)[cite: 24, 28]. |
| **24/11 a 30/11** | **Sprint 4** — Planning (`24/11`), Execução e Review (`30/11`) | `[E4-Planning]`<br>`[E4-Review]` | Validação de entradas, regras de negócio (centro de custo único na baixa e transações SQL), tratamento de erros HTTP (`SCRUM-32`) e testes ponta a ponta[cite: 24, 25, 28]. |
| **02/12** | Entrega Final e Seminário | `[EFinal]` | Publicação completa do código-fonte e da Wiki no GitHub e apresentação do sistema em funcionamento[cite: 25, 26]. |

---

## 2. Papéis no Projeto

*(Observação: Caso tenha realizado o projeto individualmente, mantenha apenas a primeira linha da tabela abaixo. Caso haja outro integrante no seu grupo, preencha a segunda linha com o nome e o papel dele.)*

| Integrante | Papel Scrum | Responsabilidades Assumidas |
| :--- | :--- | :--- |
| **Matheus Felipe Ferreira dos Santos** | **Product Owner (PO)**, Scrum Master e Desenvolvedor Full-Stack | Definição da visão do produto com base na rotina real de patrimônio da UFU, escrita e priorização das histórias no backlog, definição dos critérios de aceite, organização das sprints no Jira e desenvolvimento do frontend, backend e banco de dados. |


---

## 3. Descrição Quantitativa e Indicadores (Jira)

Abaixo estão os números consolidados do gerenciamento do projeto extraídos do Jira[cite: 26, 28]:

* **Data de Kick-off (Workshop de Requisitos):** 26/10/2026[cite: 22]
* **Data de Encerramento (Entrega Final):** 02/12/2026
* **Total de Sprints:** 4 Sprints (`S1`, `S2`, `S3` e `S4`)[cite: 27]
* **Total de Marcos / Entregas Formais:** 9 entregas (`EInicial`, `E1`, `E2-Planning`, `E2-Review`, `E3-Planning`, `E3-Review`, `E4-Planning`, `E4-Review` e `EFinal`)[cite: 22, 23, 24, 25]
* **Total de Histórias (*Stories*):** 12 histórias cadastradas (superando o mínimo obrigatório de 8 histórias)[cite: 27, 28]
* **Total de Subtarefas (*Subtasks*):** 29 subtarefas vinculadas às histórias[cite: 28]
* **Total Geral de Itens de Trabalho (*Work Items*):** 41 itens[cite: 28]
* **Percentual de Conclusão:** 100% (12/12 histórias e 29/29 subtarefas concluídas)[cite: 28]

### Evidências do Jira (Scrum Board e Gráficos Burndown)

#### Visão Geral do Backlog e Scrum Board
![Scrum Board Jira](COLE_AQUI_O_PRINT_DO_SCRUM_BOARD_JIRA)

#### Gráficos Burndown das Sprints
![Burndown Sprint 1 e 2](COLE_AQUI_O_PRINT_BURNDOWN_S1_S2)
![Burndown Sprint 3 e 4](COLE_AQUI_O_PRINT_BURNDOWN_S3_S4)

---

## 4. Análise de Transbordos de Tarefas

Ao longo das quatro iterações, o planejamento buscou equilibrar o desenvolvimento visual (frontend) com a lógica de negócio e persistência (backend e banco de dados). Todas as funcionalidades previstas foram concluídas antes do encerramento da Sprint 4, porém ocorreram **ajustes de fluxo e transbordos técnicos controlados** entre sprints intermediárias:

1. **Transição Sprint 2 $\rightarrow$ Sprint 3 (Integração de Formulários):** Na Sprint 2 foram concluídas as interfaces HTML/CSS e validações locais dos formulários de Manutenção (`SCRUM-13`), Transferência (`SCRUM-14`) e Baixa (`SCRUM-15`)[cite: 23, 28]. Contudo, o envio efetivo via `fetch` para a API REST dependia da estruturação do servidor Express e das tabelas no SQLite, sendo finalizado durante a Sprint 3 junto à história `SCRUM-33` (*Integrar ao frontend*)[cite: 24, 28].
2. **Transição Sprint 3 $\rightarrow$ Sprint 4 (Validações e Tratamento de Exceções):** Após a criação das rotas principais e do banco `sgpu_ufu.db` na Sprint 3, identificou-se a necessidade de reforçar a integridade dos dados (como bloqueio de centros de custo mistos na baixa, prevenção de itens duplicados na tabela e uso de transações SQL `BEGIN TRANSACTION` / `ROLLBACK` na criação de T.B.P.s)[cite: 2, 20]. Essas melhorias foram consolidadas na Sprint 4 dentro da história `SCRUM-32` (*Validação dos dados e tratamento dos erros*)[cite: 24, 28].

---

## 5. Backlog Inicial vs. Backlog Final

### Evolução do Escopo

* **Backlog Inicial (Kick-off / Sprint 1):** No início do projeto, o backlog foi estruturado com foco nas **atividades iniciais de configuração (`SCRUM-5`)** e nas **6 histórias de usuário orientadas às telas e fluxos principais do sistema (`SCRUM-10` a `SCRUM-15`)** — consulta de patrimônio, consulta de T.B.P., consulta de P.S.M. e formulários de manutenção, transferência e baixa[cite: 23, 28].
* **Backlog Final (Sprint 4):** À medida que a arquitetura cliente-servidor foi detalhada nas cerimônias de *Planning*, o backlog foi refinado com **6 histórias técnicas (`SCRUM-30`, `SCRUM-31`, `SCRUM-32`, `SCRUM-33` e `SCRUM-45`)** e suas respectivas subtarefas, cobrindo organização modular do backend, configuração do Express/Node.js, validação/tratamento de erros HTTP, integração frontend-backend e modelagem/integração do banco relacional SQLite, alcançando **12 histórias e 29 subtarefas**[cite: 26, 28].

### Avaliação da Execução

**Todo o escopo planejado inicialmente foi 100% executado.** Todas as 6 histórias de usuário concebidas no início do projeto estão operacionais e integradas ao banco de dados `sgpu_ufu.db`, e a adição das histórias técnicas durante o decorrer das sprints garantiu rastreabilidade completa sobre o trabalho de engenharia realizado no servidor e na camada de dados.