> Porta de entrada de API. Ideia é centralizar o acesso aos serviços.

- Problema: clientes acessando livremente os serviços geram caos.
- Gateway fornece um proxy, uma fachada, para as necessidades reais.
- Desvantagem: esse portão de entrada pode se tornar um ponto central de falha. Porém, isso facilita caso tenha que alterar alguma coisa.
- Comportamentos do Gateway: 

```
Roteamento - autorizar e redirecionar os requests
Uso de Decorator para adicionar informações necessárias aos requests.
Limitar o acesso ao conteúdo trafegado.
LoadBalance
Logging
Informar o cliente
Autenticação
SSL
```


![image](https://user-images.githubusercontent.com/52608531/191240725-538a452f-6cde-458b-a7b7-70149477b3dc.png)

_Fonte: alura_