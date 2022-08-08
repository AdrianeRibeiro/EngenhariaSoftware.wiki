### MVC
- não nasceu para web. Feito inicialmente para aplicação desktop.
- não tem intenção ser um padrão arquitetural na prática.

### Clean Architecture
- _Entidades_: em DDD, é um tipo de classe que possui uma identidade. Fica as regras de negócio.
- _UseCases_: em DDD, é application service. Usado para acessar as regras de negócio. Não depende da web, pode ser chamado de um controller, linha de comando, mensageria.
- _Adapters_: detalhes de infraestrutura. Exemplo: controllers, gateways. Pega o mundo externo (web, banco de dados) e traz de uma forma que o usecase entenda.
- _Frameworks e Drivers_: web, banco de dados, interface com usuário, banco de dados...