# Regras de Negócio

Esta seção descreve as regras de negócio que governam o funcionamento do PSC.

**Cadastro:**

* **RN01 - Unicidade de Email:** O email de cadastro deve ser único para cada usuário (motorista e prestador).
* **RN02 - Requisitos de Senha:** A senha deve ter no mínimo 8 caracteres, contendo letras maiúsculas e minúsculas, números e pelo menos um caractere especial.
* **RN03 - Validação de Dados:**  Todos os dados de cadastro devem ser validados para garantir a consistência das informações (ex: formato de email válido, ano do veículo numérico).
* **RN04 - Confirmação de Email:** Após o cadastro, o usuário deve receber um email de confirmação para ativar sua conta.

**Busca de Prestadores:**

* **RN05 - Ordenação por Proximidade:**  Na busca por prestadores, os resultados devem ser ordenados por proximidade em relação à localização do usuário, caso a localização esteja disponível.  Caso contrário, a ordenação padrão deve ser por avaliação.
* **RN06 - Filtros de Busca:**  O sistema deve permitir filtrar os resultados da busca por tipo de serviço, raio de atendimento e avaliação mínima.
* **RN07 - Disponibilidade do Prestador (Fora do MVP):**  Os resultados da busca devem considerar a disponibilidade do prestador (horário de funcionamento, dias da semana).

**Solicitação de Serviço:**

* **RN08 - Tipo de Serviço:** Uma solicitação de serviço só pode ser feita para um prestador que oferece o tipo de serviço solicitado.
* **RN09 - Localização:**  O motorista deve informar a localização do veículo para solicitar um serviço.
* **RN10 - Status da Solicitação:**  A solicitação de serviço pode ter os seguintes status: "Pendente", "Aceita", "Recusada", "Em andamento", "Concluída" e "Cancelada".
* **RN11 - Comunicação (Fora do MVP):**  Após a solicitação ser aceita, o motorista e o prestador podem se comunicar por meio de um chat dentro do aplicativo.


**Avaliação (Fora do MVP):**

* **RN12 - Avaliação Após Conclusão:**  O motorista só pode avaliar o prestador após a conclusão do serviço.
* **RN13 - Limite de Avaliações:**  Um motorista só pode avaliar um prestador uma vez por serviço solicitado.

**Tutoriais:**

* **RN14 - Conteúdo Confiável:** Os tutoriais devem conter informações precisas e confiáveis, revisadas por especialistas (se aplicável).

**(Adicione mais regras de negócio conforme necessário)**