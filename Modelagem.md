# Diagrama de Casos de Uso

[Diagrama em Mermaid - igual ao anterior]

## Descrição dos Casos de Uso

**(Continuação da descrição dos casos de uso)**

**Exemplo de Caso de Uso Detalhado:**

**Caso de Uso: Buscar Prestador**

* **Ator:** Motorista
* **Objetivo:** Encontrar prestadores de serviços que atendam às suas necessidades.

* **Pré-condições:**
    * O motorista deve estar logado no aplicativo.
    * O motorista deve ter permitido o acesso à sua localização (opcional).

* **Fluxo Principal:**

    1. O motorista acessa a tela de Busca.
    2. O motorista informa o tipo de serviço desejado (ex: "mecânico").
    3. O sistema exibe uma lista de prestadores que oferecem o serviço, ordenados por proximidade (se a localização estiver habilitada) ou por avaliação.
    4. O motorista pode refinar a busca usando filtros adicionais (ex: raio de atendimento, avaliação mínima).
    5. O motorista seleciona um prestador da lista para visualizar seus detalhes.

* **Fluxos Alternativos:**

    * **FA1 - Localização não habilitada:** Se o motorista não tiver habilitado o acesso à sua localização, o sistema exibirá uma mensagem solicitando a permissão e permitirá que o motorista informe sua localização manualmente.
    * **FA2 - Nenhum prestador encontrado:** Se nenhum prestador for encontrado para o serviço e filtros especificados, o sistema exibirá uma mensagem informando o resultado e sugerindo que o motorista amplie a área de busca ou remova alguns filtros.

* **Pós-condições:**
    * O sistema exibe uma lista de prestadores que atendem aos critérios de busca.
    * O motorista pode selecionar um prestador para visualizar seus detalhes.


**(Repita esse nível de detalhe para os outros casos de uso)**

# Diagrama de Domínio

[Diagrama em Mermaid - igual ao anterior]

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

**Exemplo:**

![Tela de Login](link-para-imagem-tela-login.png)

**Tela de Login:**  Esta tela permite que o usuário faça login no aplicativo usando seu email e senha.  Há também opções para recuperar a senha esquecida e para cadastrar uma nova conta.

[Repita para as outras telas do protótipo]