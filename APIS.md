### O que é?

- Interfaces de programação de aplicações
- Usado para acessar um tipo de serviço. Ele pode ser web ou estar dentro da linguagem de programação. Exemplo: datas 
- Padrões de API Web: RPC, Soap, Rest

### Boas práticas com rest

> Use pronomes e não verbos. A ação está no método htpp
> Não misture plural e singular. Preferência pelo plural

```
ERRADO                      CERTO
/getAllCars                 /cars
```
<br>

> Relacionamentos existentes devem estar explícitos na URL
```
Retorna uma lista de motoristas do carro 711:                      
GET /cars/711/drivers

Retorna o motorista 4 do carro 711:                      
GET /cars/711/drivers/4
```

<br>

> Idempotência: 
- Realiza uma operação mais de uma vez, o resultado precisa ser o mesmo.

![image](https://user-images.githubusercontent.com/52608531/185602935-56b215f2-1b99-4cff-a226-0f06be83b5ba.png)

<br>

> Não ignore os cabeçalhos http: 
> Content-Type, Accept, Cache

<br>

> Use aquele nome feio (HATEOAS): INFORMA QUAIS OPERAÇÕES SÃO PERMITIDAS

<br>

> Ter filtro, ordenação, paginação e seleção de campos
```
GET /cars?color=red

GET /cars?seats<=2

GET /cars?sort=manufactorer

GET /cars?fields=model,id,color

GET /cars?offset=10&limit=5
```

<br>

> Versione sua API
- Alterações que demandam alterações no cliente DEVEM gerar uma nova versão da API

```
/blog/api/v1/posts?name=Titulo do post

/blog/api/v2/title?name=Titulo do post
```

<br>

> Utilize os status HTTP corretamente

![image](https://user-images.githubusercontent.com/52608531/185606197-cd753ac9-b0dc-4370-bc6a-2ef1a7a2016a.png)
