
# Sistema de Gestão de Patrimônio Unificado - UFU (SGPU-UFU)

<p align="center">
  <img width="120" height="120" alt="Ufu_logo svg" src="https://github.com/user-attachments/assets/956e7119-acc4-4914-8423-f23c20f09618" />
</p>

## 1. Visão Geral do Sistema

O **SGPU-UFU (Sistema de Gestão de Patrimônio Unificado - UFU)** é uma aplicação web desenvolvida para centralizar, padronizar e agilizar o controle do ciclo de vida dos bens patrimoniais da Universidade Federal de Uberlândia (UFU). O sistema integra em uma única interface as rotinas de consulta cadastral, abertura e acompanhamento de ordens de manutenção, transferências entre setores e processos de baixa de equipamentos em desuso.

As principais funcionalidades do sistema incluem:

* **Consulta Unificada de Patrimônio:** Pesquisa de bens por **Número Patrimonial** ou **Código de Barras**, exibindo a ficha detalhada do equipamento (descrição, status ativo/baixado, data de aquisição, centro de custo, lotação, localização física, chefia e responsáveis), acompanhada dos históricos completos de manutenções e movimentações vinculadas ao item.
* **Sistema de Manutenção de Equipamentos (SME / P.S.M.):** Abertura de Pedidos de Serviço à Manutenção (P.S.M.) encaminhados à DIMAN, com preenchimento automático dos dados do equipamento a partir do número patrimonial ou código de barras, registro de acessórios/insumos que acompanham o bem, descrição detalhada do defeito, dados logísticos de coleta/entrega e painel de consulta de chamados.
* **Transferência de Bem Patrimonial (T.B.P.):** Criação de solicitações de transferência para um ou mais bens simultaneamente, registrando motivo, novo centro de custo, novo local, novo responsável/co-responsável e painel de confirmações administrativas (Diretor/Chefe e Responsável DIPAT), além da consulta geral de T.B.P.s.
* **Baixa de Bens em Desuso:** Fluxo dedicado ao recolhimento de equipamentos inservíveis ou em desuso destinados à **DICDE** (*Divisão de Recepção, Armazenagem e Distribuição de Equipamentos - Depósito de Itens Usados*), aplicando automaticamente a validação de negócio que exige que todos os bens de uma mesma T.B.P. pertençam ao mesmo Centro de Custo.

---

## 2. Motivação

Para contextualizar, atualmente estagio em uma das unidades acadêmicas da Universidade Federal de Uberlândia (UFU), na Faculdade de Gestão e Negócios (FAGEN), especificamente no setor de patrimônio da unidade em questão. Lá sou responsável por auxiliar em todo o ciclo de vida dos bens patrimoniais detidos pela unidade, acompanhando desde a chegada (via documentação SEI), controle de responsabilidades, consultas (S.T.P.), solicitações de reparos (P.S.M.), remanejamento (T.B.P.) e possíveis baixas (T.B.P.).

Diante disso, o SGPU-UFU nasce a partir de uma necessidade de unificar todas as ferramentas que utilizamos no dia a dia, cenário esse que não acontece hoje, pois cada tipo de demanda é destinado a um sistema web diferente, sendo o Sistema de Manutenção ao Equipamento (SME), Sistema de Transferência Patrimonial (STP) e o próprio SEI. Ao final desse projeto, espero poder centralizar todos em uma única aplicação, oferecendo: 
* **Rastreabilidade centralizada:** visualização imediata de todo o histórico de manutenções e transferências de um patrimônio em uma única tela.
* **Prevenção de erros operacionais:** preenchimento automático dos dados do bem nos formulários e validação automática de regras patrimoniais (como impedir a mistura de centros de custo distintos em uma mesma T.B.P. ou a duplicidade de itens na lista).
* **Agilidade no atendimento administrativo:** padronização das informações de coleta, entrega e responsáveis, facilitando a comunicação entre as unidades solicitantes e os setores centrais de patrimônio e manutenção.


---

## 3. Telas do Sistema

### Tela Inicial — Consulta de Patrimônio e Históricos
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3ba92875-d1ae-4b4c-8ea1-373467061a5d" />

### Sistema de Manutenção de Equipamentos (Consulta e Abertura de P.S.M.)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/717f5890-6b6d-42fe-81da-20bdd239a724" />
![Formulário de Solicitação de Manutenção]<img width="1349" height="750" alt="image" src="https://github.com/user-attachments/assets/90a1821f-e035-4ff1-9018-c4ec43ccb6f5" />

### Transferência de Bem Patrimonial e Baixa de Bens em Desuso (T.B.P.)
<img width="1366" height="699" alt="image" src="https://github.com/user-attachments/assets/e7f376b8-7d90-4ac6-afc9-0a6f246978d5" />
<img width="1349" height="768" alt="image" src="https://github.com/user-attachments/assets/edd56226-77e5-44bd-aa77-22183f8e634c" />
<img width="1348" height="768" alt="image" src="https://github.com/user-attachments/assets/aa330f72-7b24-4a76-b638-415bb27651c2" />