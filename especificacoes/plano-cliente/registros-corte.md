## Especificação dos Requisitos do Sistema

1. ### Identificação do Requisito
   - **ID:** RF-009
   - **Nome:** Registro de Cortes
   - **Módulo:** Plano Cliente
   - **Prioridade:** Baixa
  
2. ### Definição da Funcionalidade
   - O sistema deve permitir que o barbeiro realize o registro de cada corte consumido pelo cliente dentro do plano
  
3. ### Funcionalidade
   - Barbeiro localiza o cliente que chegou para cortar
   - Entra no perfil do cliente no sistema
   - Verifica se o cliente tem um plano ativo
   - Clica em registrar corte e confirma
  
4. ### Regras de Negócio
   - **RN-001:** Só é possivel realizar o registro se o cliente tiver um plano ativo no sistema.
   - **RN-002:** O sistema deve registrar a data do corte do cliente
   - **RN-003:** O sistema deve apagar visualmente deixando inativo o card do corte utilizado.
   - **RN-004:** Se o cliente tiver mais de um plano cadastrado em seu perfil, a utilização será no sistema de FILA.
