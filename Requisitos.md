# Requisitos do Next Help ❇️

Esta página detalha os requisitos funcionais e não funcionais do Next Help, que descrevem as funcionalidades que o sistema deve oferecer e as características que deve possuir.

## Requisitos Funcionais

Os requisitos funcionais descrevem *o que* o sistema deve fazer.

* **Gestão de Usuários (Motoristas):**
    * Cadastro de novos motoristas com informações essenciais (nome, email, senha).
    * Login seguro com validação de credenciais.
    * Recuperação de senha em caso de esquecimento.
    * Edição de perfil do motorista (nome, email, telefone, etc.).
    * Exclusão de conta.
* **Busca de Prestadores:**
    * Busca por tipo de serviço (mecânico, reboque, guincho, eletricista, borracheiro, etc.).
    * Filtros por localização (geolocalização ou busca por endereço/CEP), avaliação, preço e outros critérios relevantes (distância, disponibilidade, etc.).
    * Exibição clara dos resultados da busca, com informações relevantes sobre cada prestador.
* **Geolocalização:**
    * Integração com APIs de geolocalização (e.g., Google Maps API) para obter a localização do usuário e dos prestadores de serviços.
    * Exibição da localização do usuário e dos prestadores em um mapa.
    * Cálculo da distância entre o usuário e os prestadores.
* **Solicitação de Serviços:**
    * Funcionalidade para o usuário solicitar um serviço a um prestador, informando o tipo de serviço, a localização do veículo e uma descrição do problema.
    * Notificação ao prestador sobre a nova solicitação (fora do MVP).
    * Acompanhamento do status da solicitação (fora do MVP).
* **Tutoriais e Guias:**
    * Acesso a uma biblioteca de tutoriais em texto, imagens e vídeos para problemas comuns com veículos.
    * Organização dos tutoriais por categorias e subcategorias.
    * Busca de tutoriais por palavra-chave.
* **Sistema de Avaliação e Feedback (Fora do MVP):**
    * Possibilidade de avaliar e comentar sobre prestadores de serviços após a conclusão do serviço.
    * Exibição da avaliação média dos prestadores.
* **Gerenciamento de Manutenção (Fora do MVP):**
    * Registro e acompanhamento de manutenções preventivas e corretivas do veículo.
    * Agendamento de manutenções futuras e envio de lembretes.
* **Pagamento Online (Fora do MVP):**
    * Integração com gateways de pagamento para permitir o pagamento online dos serviços.

## Requisitos Não Funcionais

Os requisitos não funcionais descrevem *como* o sistema deve funcionar.

* **Segurança:**
    * Armazenamento seguro de dados sensíveis (dados pessoais, informações de pagamento - futuro). Criptografia de dados em repouso e em trânsito.
    * Autenticação robusta usando senhas fortes e, futuramente, autenticação multi-fator.
    * Autorização de acesso a recursos com base no tipo de usuário e suas permissões.
    * Implementação de medidas contra ataques comuns, como injeção de SQL (SQL injection), cross-site scripting (XSS) e cross-site request forgery (CSRF).  Utilização de práticas de desenvolvimento seguro.
* **Desempenho:**
    * Tempos de resposta rápidos para buscas, carregamento de dados e outras funcionalidades (e.g., menos de 3 segundos).
    * Otimização de código, banco de dados e queries para garantir escalabilidade e performance com um grande número de usuários.
    * Utilização de técnicas de cache para melhorar o desempenho.
* **Interoperabilidade:**
    * APIs (RESTful) bem documentadas para integração com sistemas externos (gateways de pagamento, mapas, plataformas de notificação, etc.).  Utilização de padrões abertos para facilitar a integração.
* **Confiabilidade:**
    * Alta disponibilidade do aplicativo (e.g., 99.9% de uptime), com mecanismos de tolerância a falhas e redundância.
    * Testes automatizados (unitários, de integração, de sistema) para garantir a qualidade do código, prevenir erros e garantir a estabilidade do aplicativo.  Monitoramento contínuo do aplicativo em produção.
* **Usabilidade:**
    * Interface intuitiva, fácil de usar e com design amigável, mesmo para usuários com pouca experiência em tecnologia.  Design centrado no usuário, com foco na simplicidade e na eficiência.
    * Design responsivo, que se adapta a diferentes dispositivos (smartphones, tablets) e tamanhos de tela.
* **Manutenibilidade:**
    * Código limpo, organizado, bem documentado e seguindo as melhores práticas de desenvolvimento, facilitando a manutenção, as atualizações e a colaboração entre desenvolvedores.
    * Arquitetura modular e escalável, que permite a adição de novas funcionalidades com facilidade e sem comprometer a estabilidade do sistema.
* **Portabilidade:**
    * Compatibilidade com as principais plataformas mobile (iOS e Android).  Utilização de frameworks multiplataforma para facilitar o desenvolvimento e a manutenção.
