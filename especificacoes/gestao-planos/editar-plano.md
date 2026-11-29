## Especificação dos Requisitos do Sistema

1. ### Identificação do Requisito
   - **ID:** RF-005
   - **Nome:** Editar Planos
   - **Módulo:** Gerenciar Planos
   - **Prioridade:** baixa 
  
2. ### Definição Funcional
   - O sistema deve permitir editar um plano da barbearia registrado no sistema, onde pode editar nome, quantidade de cortes e valor)
  
3. ### Premissas
   - O barbeiro deve estár logado no sistema
  
4. ### Funcionalidade (Passo a Passo)
   - Barbeiro acessa as configurações do sistema
   - Entra na aba de gerenciamento de planos da barbearia
   - Identifica o plano que deseja editar
   - Realiza mudanças nas caracteristicas do plano
   - Confirma a edição
  
5. ### Regras de Negócio (Limitações)
   - **RN-01** Dois planos não podem ter o mesmo nome
   - **RN-02** A edição das caracteristicas de um plano não pode afetar os planos vinculados aos clientes com planos já cadastrados e ativos. 
