## User Story

### Cartão de Histórias de Usuário
- **ID:** US-006
- **Título:** Restauração de Senha
- **Persona:** Barbeiro
- **Modúlo:** Autenticação
- **Prioridade:** Alta

1. ### História de Usuário
   * Eu, como *barbeiro*, gostaria de **poder realizar a restauração da minha senha**, para que eu **possa recuperar minha conta em caso de esquecimento de senha**.
  
2. ### Critérios de Aceitação
   * **CA-001:** O sistema deve permitir que o usuário possa solicitar a restauração de senha a partir de um recebimento de código via e-mail.
   * **CA-002:** O sistema só deverá enviar um código para o usuário se o e-mail informado por ele estiver cadsatrado no banco de dados.
   * **CA-003:** O sistema só poderá realizar a alteração de senha caso o código fornecido seja o mesmo que o sistema enviou para o seu e-mail.
   * **CA-004:** A senha não poderá ser igual a senha que já está cadastrada no banco de dados.
  
3. ### Requisitos Não Funcionais
   * **RNF-001:** As senhas devem ser cadastradas no banco de dados com criptografia.
   * **RNF-002:** O sistema de redefinição de senha deve seguir um fluxo simples e intuitivo ao usuário
  
4. ### Definição de Concluído
   * Todos os critérios de aceite devem estão em conformidade.
   * O requisito deverá ter seu teste unitário testado e documentado.
   * O analistá deverá testar o fluxo manualmente e validar.
