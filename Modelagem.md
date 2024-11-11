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