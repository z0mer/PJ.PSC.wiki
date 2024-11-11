# Requisitos Funcionais

Esta seção detalha os requisitos funcionais do PSC, descrevendo as funcionalidades que o sistema deve oferecer.

**Cadastro e Login:**

* **RF01 - Cadastro de Motorista:** O sistema deve permitir que o motorista se cadastre informando nome, email, senha e número de telefone (opcional). O email deve ser único. A senha deve atender a requisitos mínimos de segurança (ex: pelo menos 8 caracteres, letras maiúsculas e minúsculas, números e símbolos).
* **RF02 - Login de Motorista:** O sistema deve permitir que o motorista faça login usando seu email e senha.  Deve haver opção de recuperação de senha.
* **RF03 - Cadastro de Prestador (Fora do MVP):** O sistema deve permitir que prestadores de serviços se cadastrem, informando nome, email, senha, tipo de serviço, área de atendimento, contato e CNPJ/CPF.
* **RF04 - Login de Prestador (Fora do MVP):**  O sistema deve permitir que o prestador faça login usando seu email e senha.

**Gerenciamento de Veículos:**

* **RF05 - Cadastro de Veículo:** O sistema deve permitir que o motorista cadastre um ou mais veículos, informando marca, modelo, ano e placa.
* **RF06 - Edição de Veículo:** O sistema deve permitir que o motorista edite as informações de um veículo cadastrado.
* **RF07 - Exclusão de Veículo:** O sistema deve permitir que o motorista exclua um veículo cadastrado.


**Busca e Solicitação de Serviços:**

* **RF08 - Busca de Prestadores:** O sistema deve permitir que o motorista busque prestadores de serviços por tipo de serviço, localização e outros filtros (ex: avaliação, raio de atendimento).
* **RF09 - Visualização de Detalhes do Prestador:** O sistema deve exibir informações detalhadas sobre o prestador selecionado, incluindo nome, contato, endereço, avaliações, tipo de serviço, raio de atendimento, e preço médio dos serviços.
* **RF10 - Solicitação de Serviço:** O sistema deve permitir que o motorista solicite um serviço a um prestador, informando a localização do veículo e uma breve descrição do problema.
* **RF11 - Gerenciamento de Solicitações (Fora do MVP):** O sistema deve permitir que o prestador visualize e gerencie as solicitações de serviço recebidas, podendo aceitá-las ou recusá-las.

**Tutoriais:**

* **RF12 - Acesso a Tutoriais:** O sistema deve permitir que o motorista acesse a biblioteca de tutoriais de autoajuda, categorizados por tipo de problema.
* **RF13 - Busca de Tutoriais:** O sistema deve permitir que o motorista busque tutoriais por palavra-chave.

# Requisitos Não Funcionais

Esta seção detalha os requisitos não funcionais do PSC, que descrevem as características e restrições do sistema, como desempenho, segurança, usabilidade, etc.

**Segurança:**

* **RNF01 - Autenticação:** O sistema deve usar autenticação segura para proteger o acesso às informações dos usuários. Senhas devem ser armazenadas como hashes criptográficos.
* **RNF02 - Autorização:** O sistema deve controlar o acesso às funcionalidades de acordo com o tipo de usuário (motorista ou prestador).
* **RNF03 - Proteção de Dados:** Dados sensíveis, como informações pessoais e de pagamento (futuro), devem ser protegidos contra acesso não autorizado.  O sistema deve estar em conformidade com as leis de proteção de dados aplicáveis (LGPD).
* **RNF04 - Segurança de APIs:** As APIs do sistema devem ser protegidas contra ataques comuns, como injeção de SQL e cross-site scripting (XSS).

**Desempenho:**

* **RNF05 - Tempo de Resposta:** O tempo de resposta do sistema para a maioria das operações deve ser inferior a 3 segundos.
* **RNF06 - Escalabilidade:** O sistema deve ser escalável para suportar um grande número de usuários e solicitações simultâneas.

**Usabilidade:**

* **RNF07 - Interface Intuitiva:** A interface do aplicativo deve ser intuitiva e fácil de usar, mesmo para usuários com pouca experiência em tecnologia.
* **RNF08 - Design Responsivo:** O design do aplicativo deve ser responsivo, adaptando-se a diferentes tamanhos de tela e dispositivos.
* **RNF09 - Acessibilidade:** O aplicativo deve ser acessível a pessoas com deficiência, seguindo as diretrizes de acessibilidade (WCAG).

**Confiabilidade:**

* **RNF10 - Disponibilidade:** O sistema deve estar disponível 99,9% do tempo.
* **RNF11 - Tolerância a Falhas:** O sistema deve ser tolerante a falhas, garantindo a continuidade do serviço em caso de problemas técnicos.

**Manutenibilidade:**

* **RNF12 - Código Limpo:** O código-fonte deve ser limpo, organizado e bem documentado, facilitando a manutenção e futuras atualizações.
* **RNF13 - Arquitetura Modular:** A arquitetura do sistema deve ser modular, permitindo a adição de novas funcionalidades com facilidade.

**Portabilidade:**

* **RNF14 - Plataformas Mobile:** O aplicativo deve ser compatível com as principais plataformas mobile (iOS e Android).


**Conformidade Legal:**

* **RNF15 - LGPD:** O aplicativo deve estar em conformidade com a Lei Geral de Proteção de Dados (LGPD).