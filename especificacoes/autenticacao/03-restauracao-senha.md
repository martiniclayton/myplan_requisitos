## Especificação dos Requisitos do Sistema

1. ### Identificação do Requisito
   * **ID:** RF-003
   * **Nome:** Restauração de Senha
   * **Módulo:** Autenticação
   * **Prioridade:** Média
  
2. ### Descrição Funcional
   * O sistema deve permitir que um usuário realize uma restauração de senha informando um código de recuperação via e-mail
  
3. ### Funcionalidade (Passo a Passo)
   * Usuário acessa clica no link de redefinição de senha na página de login
   * Informa seu e-mail para receber o código de redefinição
   * Clica em enviar código para o e-mail.
   * Informa o código recebido no e-mail
   * Informa uma nova senha
   * Confirma a alteração da senha.
  
4. ### Regras de Negócio (Limitações)
   * **RN-01:** Só será possivel enviar um código de recuperação se o e-mail informado estiver cadastrado no banco de dados da aplicação.
   * **RN-02:** Só liberar o acesso a inserção de nova senha caso o código fornecido seja igual ao código enviado ao e-mail do usuário.
   * **RN-03:** A nova senha não deve ser a mesma senha que já está cadastrada no banco de dados.
