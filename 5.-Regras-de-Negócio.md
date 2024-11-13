# Regras de Negócio do Next Help ❇️

Esta página descreve as regras de negócio que governam o funcionamento do Next Help, garantindo a consistência, a segurança e a integridade do aplicativo.

## Cadastro e Perfis

* **Motoristas:**
    * **Obrigatório:**
        * Nome completo.
        * Email válido (deve ser único).
        * Senha forte (atendendo aos requisitos definidos - ver [Requisitos Não Funcionais](Requisitos/Nao-Funcionais)).
        * Pelo menos um veículo cadastrado após a criação da conta.
    * **Opcional:**
        * Número de telefone.
        * Foto de perfil.
* **Prestadores de Serviços (Fora do MVP):**
    * **Obrigatório:**
        * Nome completo (pessoa ou empresa).
        * Email válido (deve ser único).
        * Senha forte.
        * Tipo(s) de serviço(s) oferecido(s).
        * Área de atendimento (cidade, região ou raio de atuação).
        * Telefone para contato.
        * CNPJ ou CPF (deve ser único).
    * **Opcional:**
        * Descrição detalhada dos serviços.
        * Fotos de perfil/empresa e dos serviços.
        * Horário de funcionamento.
* **Validação de Email:** O sistema enviará um email de confirmação para ativar a conta após o cadastro (motoristas e, futuramente, prestadores).  O link de confirmação terá validade (ex: 24 horas).

## Busca e Solicitação de Serviços

* **Geolocalização:** A busca de prestadores de serviços deve priorizar os mais próximos à localização do usuário, utilizando a geolocalização do dispositivo ou a localização informada manualmente pelo usuário.
* **Filtros de Busca:** Os usuários devem poder filtrar prestadores por tipo de serviço, distância máxima, avaliação média e faixa de preço (futuro).
* **Disponibilidade (Fora do MVP):** O prestador poderá definir sua disponibilidade (horários e dias da semana) no aplicativo, e essa informação será considerada nos resultados da busca.
* **Solicitação de Serviço:** O usuário poderá solicitar um serviço diretamente pelo aplicativo, enviando detalhes sobre o problema, como a localização do veículo e uma descrição do problema.
* **Confirmação de Serviço (Fora do MVP):** O prestador de serviço receberá a solicitação e poderá aceitá-la ou recusá-la.  O motorista será notificado sobre a resposta do prestador.
* **Comunicação (Fora do MVP):** Após a confirmação, o usuário e o prestador poderão se comunicar pelo aplicativo por meio de um chat, para combinar detalhes do serviço, como horário e local de encontro.

## Tutoriais e Guias

* **Categorias:** Os tutoriais devem ser organizados em categorias claras e intuitivas (ex: problemas elétricos, pneus, motor, bateria, combustível, etc.).  Deve haver uma hierarquia de categorias e subcategorias, se necessário.
* **Conteúdo Confiável:** O conteúdo dos tutoriais deve ser preciso, confiável e de fácil compreensão, idealmente revisado por profissionais da área automotiva.  As fontes das informações devem ser citadas, quando apropriado.

## Avaliações e Feedback (Fora do MVP)

* **Autenticidade:** Apenas usuários que utilizaram um serviço de um prestador específico poderão avaliar e comentar sobre ele.
* **Moderação:** O sistema deve ter mecanismos para prevenir avaliações falsas, abusivas ou spam.  As avaliações passarão por um processo de moderação antes de serem publicadas.
* **Resposta do Prestador (Fora do MVP):** O prestador de serviços terá a opção de responder aos comentários e avaliações, promovendo a interação e a transparência.

## Gerenciamento de Manutenção (Fora do MVP)

* **Registro de Manutenções:** O usuário poderá registrar as manutenções preventivas e corretivas realizadas no veículo, com data, quilometragem, tipo de serviço, custo e nome do prestador (opcional).
* **Lembretes:** O sistema poderá enviar lembretes ao usuário sobre as próximas manutenções programadas, com base nas informações registradas pelo usuário ou na recomendação do fabricante do veículo.

## Financeiro (Fora do MVP)

* **Comissão:** A plataforma poderá cobrar uma comissão por cada serviço intermediado, com percentual definido e transparente para os prestadores.
* **Formas de Pagamento:** O aplicativo oferecerá opções de pagamento online (cartão de crédito, débito, carteiras digitais) e/ou pagamento em dinheiro diretamente ao prestador.  As transações online serão processadas por um gateway de pagamento seguro.

