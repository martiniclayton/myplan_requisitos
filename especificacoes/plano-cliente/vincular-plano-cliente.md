## Especificação das Funcionalidades do Sistema

1. ### Identificação do Requisito
   - **ID:** RF-007
   - **Nome:** Vincular Plano ao Cliente
   - **Módulo:** Planos Cliente
   - **Prioridade:** Alta
  
2. ### Definição da Funcionalidade
   - O sistema deve permitir que o barbeiro vincule um plano ao cliente
  
3. ### Premissas
   - O barbeiro deve estar logado no sistema
  
4. ### Funcionalidade (Passo a Passo)
   - O barbeiro acessa a página principal do sistema
   - Clica no botão de Vincular Plano ao Cliente
   - Informa os dados do cliente (Nome e WhatsApp)
   - Clica no botão selecionar plano e escolhe o plano desejado do cliente.
   - Confirma e registra o plano do cliente
  
5. ### Regras de Negócio (Limitações)
   - **RF-001:** Um cliente pode ter mais de um plano contratado, porém o sue uso sera em sistema de FILA.
   - **RN-002:** O sistema deverá armazenar o cliente no banco de dados, salvando as informações pessoais, quantidades de planos contratados, numero de cortes, data do primeiro plano (Cliente desde).
   - **RN-003:** O sistema deverá puxar do banco informando o cliente, se já estiver cadastrado, quando o barbeiro for acrescentar um novo plano a ele.
