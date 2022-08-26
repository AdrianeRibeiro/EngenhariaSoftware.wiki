### Representational State Transfer 
- É um modelo de arquitetura.
- Princípios de aplicações distribuídas.
- O Rest fornece acesso aos recursos para que o cliente REST acesse e renderize os recursos no lado do cliente. URI e IDS ajudam a identificar cada recurso.

### Princípios: 
- Comunicação ocorra entre clientes (requer recurso) e servidores (possui recurso). 
> A comunicação entre cliente e servidor ocorre através da troca de mensagens usando um padrão de solicitação (cliente) - resposta (servidor).

> Requisição consiste em: Verbo HTTP, um header, um path (caminho ou rota), um corpo que é opcional.

<br>

- Stateless (sem estado): o servidor não deve guardar dados de conexões ativas de clientes
```
Exemplo: login em um site. 
O cliente faz a requisição para o servidor. 
O servidor armazena a sessão e coloca um cookie no cliente.
Isso fere o Rest.

Alternativa é usar o JWT. Isso também auxilia na lentidão.
```


- Interface uniforme:
```
Linguagem comum entre clientes e servidores
Manipulação de recurso através de representações. Exemplo: utilizar body JSON, XML
Semântica dos verbos HTTP: GET, POST, PUT, DELETE. Isso existe dos dois lados: cliente e vendedor
```
