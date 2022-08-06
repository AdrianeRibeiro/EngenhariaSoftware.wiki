- Ideia é isolar toda a regra de negócio (domínio).
- A regra de negócio não sabe do mundo externo.
- Toda comunicação que não está relacionada ao domínio fica no mundo externo.
- A comunicação com o domínio é feito por meio de uma porta.
- A porta envia a mensagem/dado para um adaptador 


```
Tipos de adapters: 
1. primário: recebem o dado e enviam para a regra de negócio. 
Exemplo: requisição http

2. secundário: pegam os dados da regra de negócio e enviam para fora da aplicação. 
Exemplo: nanco de dados, mensageria.
```

```
Para MVC:
Adapter - controller
Service - Regras de negócio
```