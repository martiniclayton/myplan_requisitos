## User story

### Cartão de História de Usuário
- **ID:** US-007
- **Título:** Cadastrar Plano para o Cliente
- **Persona:** Barbeiro
- **Módulo:** Gestão de Planos
- **Prioridade:** Alta

1. ### História de Usuário
   - Eu, como **barbeiro**, quero poder cadastrar um plano para meu cliente para que eu possa **acessar os planos cadastrados a qualquer momento no sistema.**

2. ### Critérios de Aceite
   - **CA-001:** O sistema deve permitir o cadastro de um plano para um cliente, vinculando um plano da barbearia com o cliente, salvando no banco de dados o seu nome, WhatsApp e o plano escolhido.
   -  **CA-002:** O sistema deve aceitar o cadastro de somente de modelos de planos que estão cadastrados no sistema.
   -  **CA-003:** O sistema deve só permitir o cadastro de plano de cliente se os campos de Nome e WhatsApp estiverem preenchidos.
   -  **CA-004:** O sistema deverá buscar através do WhatsApp no banco de dados caso o cliente já esteja cadastrado.

3. ### Requisitos Não Funcionais
   - **RNF-001:** O fluxo deverá ser bem simples e intuitivo para o usuário, sendo realizado em poucas etapas.
   - **RNF-002:** A busca no banco de dados de um cliente deverá ser efetuado de forma automatica, sem que o barbeiro solicite.

4. ### Definição de Concluído
   - Todos os critérios de aceite deverão ser testados e validados.
   - O fluxo da funcionalidade deverá ser testada manualmente e validada.
