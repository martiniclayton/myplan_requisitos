## User story

### Cartão de História de Usuário
- **ID:** US-009
- **Título:** Excluir Plano de um Cliente
- **Persona:** Barbeiro
- **Módulo:** Gestão de Planos
- **Prioridade:** Alta

1. ### História de Usuário
   - Eu, como **barbeiro**, quero poder **excluir um plano cadastrado de um cliente** em casos de **ter vinculado um cliente de forma errada**.

3. ### Critérios de Aceite
   - **CA-001:** O sistema deve permitir o barbeiro exclua um plano de um cliente.
   - **CA-002:** O sitema só poderá aceitar a exclusão caso o plano em que o barbeiro deseja excluir não tenha sido utilizado.
   - **CA-003:** O sistema deverá informar com um modal uma confirmação para que o barbeiro confirme a exclusão do plano.

3. ### Requisitos Não Funcionais
   - **RNF-001:** O fluxo deverá ser bem simples e intuitivo para o usuário, sendo realizado em poucas etapas.
   - **RNF-002:** A busca no banco de dados de um cliente deverá ser efetuado de forma automatica, sem que o barbeiro solicite.

4. ### Definição de Concluído
   - Todos os critérios de aceite deverão ser testados e validados.
   - O fluxo da funcionalidade deverá ser testada manualmente e validada.
