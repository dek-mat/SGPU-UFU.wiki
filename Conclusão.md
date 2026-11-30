# Conclusão

O desenvolvimento do **Sistema de Gestão de Patrimônio Unificado - UFU (SGPU-UFU)** permitiu aplicar, de forma integrada, conceitos de engenharia de software, gerenciamento ágil de projetos e desenvolvimento web full-stack em um problema real inspirado na rotina administrativa da universidade.

---

## 1. Lições Aprendidas

### Práticas de Processo e Gestão Ágil
* **Decomposição e Rastreabilidade no Backlog:** Quebrar as funcionalidades principais em histórias de usuário (`SCRUM-10` a `SCRUM-15`), histórias técnicas (`SCRUM-30` a `SCRUM-33`, `SCRUM-45`) e 29 subtarefas ao longo das 4 sprints tornou o progresso visível e evitou bloqueios grandes nas entregas parciais (*Reviews*).
* **Refinamento Contínuo entre Sprints:** As cerimônias de *Planning* e *Review* evidenciaram que o backlog não é estático — a inclusão de histórias técnicas voltadas à estruturação do servidor, validação de dados e integração com o banco garantiu que o trabalho de infraestrutura fosse devidamente estimado e acompanhado.
* **Alinhamento com o Domínio Real:** Partir das regras reais de patrimônio da UFU (como a exigência de Centro de Custo único nas guias de recolhimento para a DICDE e a rastreabilidade completa de manutenções e transferências) ajudou a definir critérios de aceite claros desde o início.

### Práticas de Desenvolvimento e Arquitetura
* **Separação de Responsabilidades:** Dividir a aplicação entre interfaces estáticas (`HTML5/CSS3/JS`), camada de serviços REST (`server.js` com Node.js/Express) e camada de persistência (`database.js` com SQLite3) facilitou a manutenção do código e o isolamento de falhas.
* **Consistência e Integridade de Dados:** A utilização de chaves estrangeiras ativas (`PRAGMA foreign_keys = ON`), tabela associativa N:N (`tbp_patrimonio`) e transações explícitas (`BEGIN TRANSACTION`, `COMMIT` e `ROLLBACK`) demonstrou na prática a importância de garantir atomicidade em operações que envolvem múltiplas tabelas.
* **Reuso de Estruturas e Interface:** Padronizar folhas de estilo (`style.css`, `formularios.css`, `tabela.css`) e unificar os fluxos de *Transferência* e *Baixa* em uma mesma estrutura de T.B.P. reduziu duplicação de código e manteve a coerência visual em todo o sistema.

---

## 2. Dificuldades Encontradas

* **Transição de Ambiente Estático para Servidor Node.js + SQLite:** Inicialmente, o projeto foi estruturado apenas com páginas estáticas locais. Migrar para uma arquitetura cliente-servidor com Express e integrar o driver nativo `sqlite3` exigiu adaptação na organização das pastas (`public/`) e na configuração do ambiente de execução.
* **Integração Frontend-Backend e Tratamento de Erros HTTP:** Durante a conexão das telas com a API via `fetch`, ocorreram erros de roteamento, falhas na interpretação de respostas JSON e necessidade de padronizar os retornos HTTP (`400`, `404`, `500`) para exibir mensagens claras ao usuário.
* **Ajustes de Layout e Manipulação Dinâmica do DOM:** Corrigir sobreposição de bordas em tabelas com muitas colunas (`tabela.css`), garantir o alinhamento responsivo dos formulários e substituir as linhas estáticas de prototipação pelo preenchimento dinâmico vindo do banco demandaram ciclos extras de refinamento visual.
* **Curva de Aprendizado com Git e GitHub:** Por não possuir familiaridade prévia com ferramentas de versionamento, a configuração inicial do repositório, a definição da identidade de autor no Git e a estruturação da documentação técnica diretamente na Wiki exigiram dedicação adicional durante as sprints.

---

## 3. Considerações Finais e Trabalhos Futuros

Ao final das 4 sprints, todas as 12 histórias planejadas foram concluídas e integradas, entregando um sistema funcional para consulta patrimonial, abertura de ordens de manutenção (P.S.M.) e registro de transferências e baixas (T.B.P.). Como evoluções futuras, o sistema pode incorporar autenticação institucional por perfil (solicitante, chefia de unidade, DIMAN e DIPAT), fluxos de aprovação eletrônica para as confirmações de T.B.P. e atualização automática do status e localização do bem no cadastro principal após a conclusão de uma transferência ou baixa.