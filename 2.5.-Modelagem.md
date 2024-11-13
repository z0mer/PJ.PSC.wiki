# Diagrama de Casos de Uso

[FOTO DO DIAGRAMA AQUI!]

## Descrição dos Casos de Uso

**Atores:**

* **Motorista:** Usuário do aplicativo que busca serviços automotivos.
* **Prestador:** Profissional ou empresa que oferece serviços automotivos (mecânico, guincho, etc.).

**Casos de Uso - Motorista:**

* **Cadastrar-se:** Permite ao motorista criar uma conta no Next Help, fornecendo informações como nome, email e senha.
* **Cadastrar Veículo:** Permite ao motorista cadastrar um ou mais veículos em sua conta, informando marca, modelo, ano, etc.
* **Login Motorista:**  Permite o acesso do motorista ao aplicativo após a autenticação.
* **Buscar Prestador:** Permite ao motorista buscar prestadores de serviços por tipo de serviço, localização e outros filtros.
* **Visualizar Detalhes do Prestador:** Permite ao motorista visualizar informações detalhadas sobre um prestador selecionado, como avaliações, localização, contato, serviços oferecidos e preços.
* **Solicitar Serviço:** Permite ao motorista enviar uma solicitação de serviço a um prestador escolhido.
* **Avaliar Prestador:**  Permite ao motorista avaliar a qualidade do serviço prestado, deixando um feedback (nota e comentário).
* **Acessar Tutoriais:** Permite ao motorista acessar a biblioteca de tutoriais de autoajuda.
* **Gerenciar Perfil:** Permite ao motorista editar suas informações de perfil, como nome, email, telefone e senha.
* **Sair:** Encerra a sessão do motorista no aplicativo.


**Casos de Uso - Prestador:**

* **Cadastrar-se (Fora do MVP):** Permite ao prestador criar uma conta no Next Help, fornecendo informações como nome, email, senha, tipo de serviço, área de atendimento, etc.
* **Login Prestador (Fora do MVP):** Permite o acesso do prestador ao aplicativo após a autenticação.
* **Visualizar Solicitações (Fora do MVP):** Permite ao prestador visualizar as solicitações de serviço recebidas.
* **Aceitar/Recusar Solicitação (Fora do MVP):** Permite ao prestador aceitar ou recusar uma solicitação de serviço.
* **Atualizar Status do Serviço (Fora do MVP):** Permite ao prestador atualizar o status do serviço (ex: "A Caminho", "Em Andamento", "Concluído").
* **Gerenciar Perfil (Fora do MVP):** Permite ao prestador editar suas informações de perfil, como nome, email, telefone, tipo de serviço, área de atendimento, etc.
* **Sair (Fora do MVP):** Encerra a sessão do prestador no aplicativo.


**Observações:**

* Os casos de uso marcados como "(Fora do MVP)"  não fazem parte do Produto Mínimo Viável e serão implementados em versões futuras do aplicativo.
* Este diagrama e a descrição dos casos de uso podem ser refinados e expandidos conforme o projeto evolui.  Diagramas de sequência ou de atividades podem ser adicionados para detalhar ainda mais o fluxo de cada caso de uso.


# Diagrama de Domínio

[FOTO DO DIAGRAMA VAI AQUI!]

## Descrição das Classes

**1. Motorista:**

* `id`: Identificador único do motorista (inteiro, chave primária).
* `nome`: Nome completo do motorista (texto, não nulo).
* `email`: Endereço de email do motorista (texto, único, não nulo).  Serve como login.
* `senha`: Hash criptográfico da senha do motorista (texto, não nulo). Armazenada de forma segura para proteger a privacidade do usuário.
* `telefone`: Número de telefone do motorista (texto, opcional).
* `data_cadastro`: Data e hora do cadastro do motorista (data/hora).
* `ultimo_login`: Data e hora do último login do motorista (data/hora, opcional).
* `ativo`: Indica se a conta do motorista está ativa (booleano).  Permite desativar contas sem excluí-las do banco de dados.
* `localizacao_id`:  ID da localização principal do motorista (inteiro, chave estrangeira, opcional). Referencia a tabela `Localizacao`.

**2. Veículo:**

* `id`: Identificador único do veículo (inteiro, chave primária).
* `motorista_id`: ID do motorista proprietário do veículo (inteiro, chave estrangeira, não nulo). Referencia a tabela `Motorista`.
* `marca`: Marca do veículo (texto, não nulo). Ex: "Volkswagen", "Ford", etc.
* `modelo`: Modelo do veículo (texto, não nulo). Ex: "Gol", "Fiesta", etc.
* `ano`: Ano de fabricação do veículo (inteiro, não nulo).
* `placa`: Placa do veículo (texto, único, opcional).
* `chassi`: Número do chassi do veículo (texto, único, opcional).
* `cor`: Cor do veículo (texto, opcional).
* `foto`: URL da foto do veículo (texto, opcional).

**3. Manutenção:** (descrição similar às anteriores, incluindo tipo de dado e restrições/observações)

**4. Prestador:** (descrição similar às anteriores)

**5. Serviço:** (descrição similar às anteriores)

**6. Localização:** (descrição similar às anteriores)

**7. Solicitação:** (descrição similar às anteriores)

**8. Avaliação:** (descrição similar às anteriores)


**Relacionamentos:**

* Um Motorista pode ter vários Veículos (1:N).
* Um Veículo pode ter várias Manutenções (1:N).
* Um Prestador pode oferecer vários Serviços (1:N).
* Uma Solicitação é feita por um Motorista (N:1).
* Uma Solicitação é atendida por um Prestador (N:1).
* Uma Solicitação se refere a um Serviço (N:1).
* Uma Solicitação pode ter uma Avaliação (1:1).
* Um Motorista pode ter uma Localização principal (1:1, opcional).
* Um Prestador tem uma Localização principal (1:1).
* Uma Manutenção pode ter uma Localização (1:1, opcional).
* Uma Solicitação tem uma Localização (1:1).

# Protótipos

[Nesta seção, inclua imagens dos seus protótipos, com legendas explicativas para cada tela.  Se possível, crie um protótipo interativo usando uma ferramenta como Figma, Adobe XD ou InVision e inclua o link aqui.]
