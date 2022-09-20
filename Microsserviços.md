### Sistema monolíto

- Demoras no deploy
- Falhas podem derrumar o sistema todo
- 1 projeto = 1 tecnologia

### Arquitetura de microsserviços

- Cada parte do sistema é um serviço independente
- Comunicação pode ocorrer via API
- Projetos independentes = tecnologias independentes
- Falha em 1 serviço é isolada
- Deploys menores e mais rápidos
- Maior complexidade de desenvolvimento e infra
- Debug mais complexo
- Diversas tecnologias pode ser um problema
- Monitoramento é crucial e mais complexo 

### Quando usar?

- Começa com monolíto e caso seja necessário vai quebrando em microsserviços


### Tipos de microsserviços

- Data service: tipo de serviço que fornece acesso a um banco de  dados.
- Business service: aglomerado de data service. Expõe acesso a dados e possui regras.
- Translation service: serviço de tradução. Permite a entrada de dados e envia essa requisição para um sistema externo. Se api mudar, altera num lugar só.
- Edge service: permite especificidade para um cliente. Exemplo: no mobile, por exemplo, retorna só um vídeo, não retorna fórum, perguntas para poupar banda.
