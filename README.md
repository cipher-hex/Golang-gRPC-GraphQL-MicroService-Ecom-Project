# Go gRPC GraphQL Microservices

This project demonstrates a robust microservices architecture using **gRPC** for high-performance inter-service communication and **GraphQL** as a unified API gateway. It includes dedicated services for account management, product catalog, and order processing, each with its own isolated database.

## Architecture

The system is composed of the following microservices:

- **Account Service**: Manages user accounts. Uses **PostgreSQL**.
- **Catalog Service**: Manages products. Uses **Elasticsearch** for advanced search capabilities.
- **Order Service**: Manages orders. Uses **PostgreSQL**.
- **GraphQL Gateway**: Acts as the single entry point for clients, routing requests to the appropriate gRPC services.

## Tech Stack

- **Language**: Go
- **Communication**: gRPC (Inter-service), GraphQL (Client-facing)
- **Databases**: PostgreSQL, Elasticsearch
- **Containerization**: Docker, Docker Compose

## Project Structure

```
├── account/      # Account service (gRPC + PostgreSQL)
├── catalog/      # Catalog service (gRPC + Elasticsearch)
├── order/        # Order service (gRPC + PostgreSQL)
├── graphql/      # GraphQL Gateway (merges all services)
└── docker-compose.yaml
```

## Getting Started

1. Clone the repository:

   ```
   git clone <repository-url>
   cd <project-directory>
   ```

2. Start the services using Docker Compose:

   ```
   docker-compose up -d --build
   ```

3. Access the GraphQL playground at `http://localhost:8000/playground`

## Development

### Protobuf Generation

If you modify the `.proto` files, regenerate the Go code using:

```bash
# Install protoc and plugins first
protoc --go_out=./pb --go-grpc_out=./pb account.proto
```

## GraphQL API Usage

The GraphQL API provides a unified interface to interact with all the microservices.

### Query Accounts

```graphql
query {
  accounts {
    id
    name
  }
}
```

### Create an Account

```graphql
mutation {
  createAccount(account: { name: "New Account" }) {
    id
    name
  }
}
```

### Query Products

```graphql
query {
  products {
    id
    name
    price
  }
}
```

### Create a Product

```graphql
mutation {
  createProduct(
    product: { name: "New Product", description: "A new product", price: 19.99 }
  ) {
    id
    name
    price
  }
}
```

### Create an Order

```graphql
mutation {
  createOrder(
    order: {
      accountId: "account_id"
      products: [{ id: "product_id", quantity: 2 }]
    }
  ) {
    id
    totalPrice
    products {
      name
      quantity
    }
  }
}
```

### Query Account with Orders

```graphql
query {
  accounts(id: "account_id") {
    name
    orders {
      id
      createdAt
      totalPrice
      products {
        name
        quantity
        price
      }
    }
  }
}
```

## Advanced Queries

### Pagination and Filtering

```graphql
query {
  products(pagination: { skip: 0, take: 5 }, query: "search_term") {
    id
    name
    description
    price
  }
}
```

### Calculate Total Spent by an Account

```graphql
query {
  accounts(id: "account_id") {
    name
    orders {
      totalPrice
    }
  }
}
```
