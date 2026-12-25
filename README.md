# E-commerce com Microsserviços (Spring Boot + Spring Cloud)

![Java](https://img.shields.io/badge/Java-21-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2025.0-6DB33F?style=flat-square&logo=spring&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Projeto de estudo prático de microsserviços em Java com **Spring Cloud**: descoberta dinâmica de serviços com **Eureka**, roteamento centralizado com **API Gateway** e comunicação HTTP entre serviços usando `@LoadBalanced RestTemplate`.

## Arquitetura dos serviços

```mermaid
flowchart LR
    C["Cliente HTTP"] -->|"Porta 8040"| GW["api-gateway"]
    GW -->|"/api/products/**"| CAT["product-catalog-service (:8081)"]
    GW -->|"/api/orders/**"| ORD["order-service (:8082)"]
    ORD -->|"RestTemplate (@LoadBalanced)"| CAT
    GW -.->|"Service Discovery"| EU["ServiceDiscovery / Eureka (:8761)"]
    CAT -.->|"Registro"| EU
    ORD -.->|"Registro"| EU
```

| Pasta / Módulo | Nome no Eureka | Porta | Papel |
| :--- | :--- | :---: | :--- |
| `ServiceDiscovery` | — | `8761` | Servidor Eureka onde todos os microsserviços se registram |
| `api-gateway` | `api-gateway` | `8040` | Ponto único de entrada; roteia `/api/products/**` e `/api/orders/**` removendo o prefixo `/api` |
| `catalogoProduto` | `product-catalog-service` | `8081` | Mantém catálogo inicial em memória e expõe consulta de produtos |
| `Pedido` | `order-service` | `8082` | Recebe pedidos, consulta o catálogo pelo nome do serviço no Eureka, valida estoque e calcula o total |

## Endpoints (via API Gateway em `http://localhost:8040`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/products` | Lista todos os produtos do catálogo |
| `GET` | `/api/products/{id}` | Busca um produto pelo ID (`1`, `2` ou `3`) |
| `POST` | `/api/orders` | Cria um pedido consultando preço e estoque no `product-catalog-service` |

### Exemplo de criação de pedido

```bash
curl -X POST http://localhost:8040/api/orders \
  -H "Content-Type: application/json" \
  -d '{"productId": 1, "quantity": 2}'
```

## Como rodar localmente

### Pré-requisitos
- JDK 21+
- Maven (ou usar o `./mvnw` incluído em cada pasta)

### Ordem de inicialização

Abra 4 terminais a partir da raiz do repositório e suba os serviços nesta ordem:

```bash
# 1. Eureka Server (aguarde subir em http://localhost:8761)
cd ServiceDiscovery && ./mvnw spring-boot:run

# 2. Catálogo de Produtos (porta 8081)
cd catalogoProduto && ./mvnw spring-boot:run

# 3. Serviço de Pedidos (porta 8082)
cd Pedido && ./mvnw spring-boot:run

# 4. API Gateway (porta 8040)
cd api-gateway && ./mvnw spring-boot:run
```

Acesse `http://localhost:8761` para confirmar que `API-GATEWAY`, `ORDER-SERVICE` e `PRODUCT-CATALOG-SERVICE` aparecem registrados no painel do Eureka.

## Evoluções planejadas

- Persistir catálogo e pedidos em bancos independentes (PostgreSQL) com baixa de estoque real.
- Adicionar resiliência nas chamadas entre serviços com Resilience4j (Circuit Breaker e Retry).
- Orquestrar os 4 módulos com `docker-compose.yml`.

## Licença

MIT — veja [LICENSE](LICENSE).
