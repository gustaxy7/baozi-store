# Baozi Store – API REST

API REST simples para controle de clientes, produtos e pedidos da Baozi Store (loja de pão chinês).

**Disciplina:** Desenvolvimento Web Back-End
**Tecnologias:** Java 17, Spring Boot 3.5, Spring Data JPA, H2 (ou MySQL), Postman

## Como executar

Pré-requisitos: JDK 17+ e Maven.

```bash
mvn spring-boot:run
```

A API sobe em `http://localhost:8080`. Por padrão usa o banco **H2** (arquivo em `./data`), sem instalar nada.
Console do H2: `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:file:./data/baozidb`, usuário `sa`, senha vazia).

Para usar **MySQL**, veja as linhas comentadas em `src/main/resources/application.properties`.

## Estrutura (MVC)

```
src/main/java/br/com/baozistore
├── BaoziStoreApplication.java
├── model        -> Cliente, Produto, Pedido (entidades JPA)
├── repository   -> ClienteRepository, ProdutoRepository, PedidoRepository
└── controller   -> ClienteController, ProdutoController, PedidoController
```

## Entidades

| Entidade | Campos |
|----------|--------|
| Cliente  | id (Long), nome (String), clienteDesde (LocalDate) |
| Produto  | id (Long), nome (String), preco (BigDecimal), estoque (Boolean) |
| Pedido   | id (Long), cliente (FK cliente_id), produto (FK produto_id), quantidade (Integer) |

## Endpoints

Valem para `/clientes`, `/produtos` e `/pedidos`:

| Método | Rota | Descrição |
|--------|------|-----------|
| POST   | `/{recurso}`      | Criar |
| GET    | `/{recurso}/{id}` | Consultar por ID |
| GET    | `/{recurso}`      | Listar todos |
| DELETE | `/{recurso}/{id}` | Apagar |
| PUT    | `/{recurso}/{id}` | Atualizar (opcional) |

## Exemplos de corpo (JSON)

Cliente:
```json
{ "nome": "Gustavo5410150", "clienteDesde": "2026-11-24" }
```

Produto:
```json
{ "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }
```

Pedido (informe apenas os ids do cliente e do produto):
```json
{ "cliente": { "id": 1 }, "produto": { "id": 1 }, "quantidade": 10 }
```

## Testes

Importe `BaoziStore.postman_collection.json` no Postman e execute as requisições na ordem numerada.
