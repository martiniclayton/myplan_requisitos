## User Story

### Cartão de História de Usuário
* **ID:** US-002
* **Título:** Login no Sistema
* **Persona:** Barbeiro
* **Prioridade:** Alta
* **Módulo:** Atutenticação

1. ### História de Usuário
   * Eu, como **barbeiro**, desejo conseguir **realizar o login na plataforma**, para **obter acesso aos dados da minha barbearia e os planos de cortes dos meus clientes.**
  
2. ### Premissas

3. ### Critérios de Aceitação
   * **CA-001:** O sistema deve permitir que um usuário realize login na plataforma informando seus dados de credenciais como e-mail ou telefone e a sua senha.
   * **CA-002:** Caso o usuário informe um e-mail ou telefone ou a senha que não exista no banco de dados, deverá receber uma mensagem de feedback: "[E-mail/ telefone] ou senhas inválidos".
   * **CA-003:** O sistema deve disparar uma mensagem iformando: "Insira seus dados para realizar o login", caso o usuário deixe campos do login em brancos.
  
4. ### Requisitos Não Funcionais
   * **RNF-001:** Credenciais deverão ser transmitidas via https/tls
   * **RNF-002** Sessões devem expirar o token em cerca de 1h, e deverá solicitar a verificação para continuar logado.
   * **RNF-003:** A conclusão da autenticação de login não deve ultrapassar o tempo máximo de 2 segundos.
   * **RNF-004:** O fluxo de login deve ser simples e intuitivo, com feedbacks visuais e indicação de carregamento.
   * **RNF-005:** A tela deve funcionar e se adaptar em todas as plataformas de navegadores.
