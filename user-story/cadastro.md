## User Story

### Cartão de História de Usuário
- **ID:** US-001
- **Título:** Cadastro de Barbearia
- **Persona:** Barbeiro
- **Prioridade:** Alta
- **Módulo:** Autenticação

1. ### História de Usuário
   * Eu, como **barbeiro**, quero **poder cadastrar minha barbearia no sistema** para que eu possa **gerenciar os planos dos meus clientes**.
  
2. ### Premissas
   * Sem premissa, qualquer pessoa pode reallizar o cadastro no sistema.
  
3. ### Critérios de Aceitação
   * **CA-001:** Ao informar os dados necessários para o cadastro (Nome do barbeiro responsavél, nome da barbearia, endereço, telefone, e-mail e senha), o sistema deverá guardar esses registros em um banco de dados.
   * **CA-002:** O sistema deve impedir o cadastro se os dados informados (e-mail ou número de telefone) já estiverem cadastrados no sistema, informando a mensagem de: "Não foi possivel concluir o cadastro, pois o sistema identificou que os dados fornecidos já estão vinculados a uma conta no sistema".
   * **CA-003:** O sistema deve impedir que o cadastro seja realizado se algum campo nçao estiver preenchido. Informar a mensagem: "Por favor, preencha todos os campos necessários para realizar o cadastro".
   * **CA-004:** O sistema deverá disparar uma mensagem de feedback quando o cadastro estiver sido realizado com sucesso.
  
4. ### Requisitos Não Funcionais
   * **RNF-001:** O sistema deverá armazenar a senha de forma criptografada, para garantir a segurança das credenciais do usuário.
   * **RNF-002:** O sistema deverá armazenar o e-mail com asteristicos, limitando que qualquer pessoa com acesso ao banco visualize os dados do cliente.
   * **RNF-003:** A interface do sistema deverá se adaptar a todos os tipos de telas, como desktop, tablet e mobile.
   * **RNF-004:** O dados enviados pelo cadastro deverá ser repassado somente em conexões seguras criptografadas.
  
5. ### Definição de Concluído
   * Todos os critérios de aceitação deverão ser validados por testes de funcionalidades por casos de testes.
   * Funcionalidade deve possuir testes unitários.
   * Funcionalidade testestada e aprovada no fluxo manual.
