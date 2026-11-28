## Especificação dos Requisitos do Sistema

1. ### Identificação do Requisito
   * **ID**: RF-001
   * **Nome**: Cadastro de barbearia
   * **Módulo**: Autenticação
   * **Prioridade**: Alta
  
2. ### Descrição Funcional
   * O sistema deve permitir que uma barbearia se cadastre na aplicação com os dados de nome do estabelecimento, nome do responsável, endereço, e-mail, telefone e senha.
  
3. ### Funcionalidade (Passo a Passo)
   * Barbearia acessa o sistema e clica no botão de cadastrar novo estabelecimento
   * Informa seus dados pessoais e da barbearia
   * Aperta no botão de cadastrar para confirmar o cadastro.
  
4. ### Regras de Negócio (Limitações)
   * **RN-001**: Todos os campos devem ser obrigatório o preenchimento
   * **RN-002**: O sistema só pode ter um cadastro por barbearia (Não pode ser aceito o cadastro de uma barbearia já cadastrada). Sendo verificado a persistencia por telefone e e-mail.
