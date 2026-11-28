# Baozi Store - API REST

É uma API para controlar clientes, produtos e pedidos de uma loja de pãozinho chinês, feita com Java, Spring Boot e Spring Data JPA. O banco é o H2.

## Como rodar

Precisa do JDK 17 ou mais novo. Abra o projeto na IDE (usei o Eclipse) e execute a classe `BaoziStoreApplication`. Também dá para rodar com `mvn spring-boot:run`. A API sobe em `http://localhost:8080`.

O H2 fica na memória, então não precisa instalar nada, mas os dados somem quando a API é desligada. Para ver as tabelas, abra `http://localhost:8080/h2-console` com a URL `jdbc:h2:mem:baozidb`, usuário `sa` e senha vazia.

## Como funciona

O projeto tem três pacotes:

- `model`: as classes Cliente, Produto e Pedido, que viram tabelas no banco.
- `repository`: interfaces do Spring Data JPA que salvam e buscam os dados.
- `controller`: recebem as requisições, conferem os dados e respondem em JSON.

As três entidades têm os mesmos endpoints. Exemplo com clientes:

- `POST /clientes` cadastra
- `GET /clientes` lista todos
- `GET /clientes/{id}` consulta por id
- `DELETE /clientes/{id}` exclui

Para produtos e pedidos é só trocar por `/produtos` e `/pedidos`.

O pedido guarda o `clienteId`, o `produtoId` e a quantidade. Antes de salvar, o controller confere se o cliente e o produto existem. Um cliente ou produto que já está em um pedido não pode ser excluído.

Exemplo de pedido:

```json
{ "clienteId": 1, "produtoId": 1, "quantidade": 5 }
```

## Testes

Os testes foram feitos no Postman. A coleção está na pasta `postman`: é só importar o arquivo e trocar a variável `clienteNome` pelo nome do cliente.