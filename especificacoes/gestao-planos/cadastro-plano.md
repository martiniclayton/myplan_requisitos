## Especificação dos Requisitos do Sistema

1. ### Identificação do Requisito
   - **ID:** RF-004
   - **Nome:** Cadastro de Planos
   - **Módulo:** Gestão de Planos
   - **Prioridade:** Alta
  
2. ### Descrição Funcional
   - O sistema deve permitir que o usuário(barbeiro) realize o cadastro dos planos utilizados em sua barbearia, registrando o nome do plano, quantidade de cortes e valor.
  
3. ### Premissas
   - O usuário barbeiro deve estar logado no sistema
  
4. ### Funcionalidades (Passo a Passo)
   - Barbeiro acessa o sistema
   - Acessa a aba de configurações
   - Clica em gerenciar planos
   - Clica no botão de adicionar novo plano da barbearia
   - Informa os dados do plano (Nome do plano, quantidade de cortes e valor)
   - Confirma e cadastra o plano
  
5. ### Regras de Negócio (Limitações)
   - **RN-001:** O sistema não deve permitir o cadastro de dois planos com o mesmo nome.
   - **RN-002:** Todos os campos devem ser preenchidos para o cadastro do plano ser aceito.
