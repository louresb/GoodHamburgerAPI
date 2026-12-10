# GoodHamburgerAPI

[![Status do build](https://github.com/louresb/GoodHamburgerAPI/actions/workflows/build-and-test.yml/badge.svg)](https://github.com/louresb/GoodHamburgerAPI/actions/workflows/build-and-test.yml)
![Status](https://img.shields.io/badge/Status-Concluded-green)

Este repositório contém um desafio técnico focado em back-end, desenvolvido com C# e .NET 8. Ele implementa um sistema de gerenciamento de pedidos para uma hamburgueria, incluindo as regras de negócio e de desconto exigidas e uma interface opcional em Blazor WebAssembly.

## 🎯 Objetivo do Projeto

Criar uma Web API usando ASP.NET Core 8 para gerenciar os pedidos de uma hamburgueria.

### 📝 Regras de Negócio

- Três opções de sanduíche:
  - X Burger – $5.00
  - X Egg – $4.50
  - X Bacon – $7.00
- Extras:
  - Batatas fritas – $2.00
  - Refrigerante – $2.50

### 💡 Regras de Desconto
- Sanduíche + Batatas fritas + Refrigerante → **20% de desconto**
- Sanduíche + Refrigerante → **15% de desconto**
- Sanduíche + Batatas fritas → **10% de desconto**

**Restrição importante:**
- Cada pedido deve conter no máximo **um** sanduíche, uma porção de batatas fritas e um refrigerante.
- Se forem enviados itens duplicados, a API retorna um erro.

### 🛠️ Endpoints Obrigatórios
- `GET /api/products` – Listar todos os sanduíches e extras
- `GET /api/products/sandwiches` – Listar apenas os sanduíches
- `GET /api/products/extras` – Listar apenas os extras
- `POST /api/orders` – Criar um pedido (com descontos aplicados)
- `GET /api/orders` – Listar todos os pedidos
- `GET /api/orders/{id}` – Obter pedido por ID
- `PUT /api/orders/{id}` – Atualizar um pedido
- `DELETE /api/orders/{id}` – Excluir um pedido

### 📦 Restrições
- Não exige autenticação
- Todos os dados são tratados em memória
- Requisições testadas via Swagger 

---

## 📦 Estrutura do Projeto

```text
GoodHamburgerAPI/
├── src/
│   ├── GoodHamburger.Api                  --> ASP.NET Core Web API
│   │   └── Dockerfile                     --> Build Docker para a API
│   ├── GoodHamburger.Web                  --> Front-end Blazor WebAssembly 
│   │   └── Dockerfile                     --> Build Docker para o front-end Web
│   ├── GoodHamburger.Domain               --> Modelos de negócio e enums
│   ├── GoodHamburger.DomainInterfaces     --> Contratos (interfaces) para serviços
│   └── GoodHamburger.Infra                --> Implementação dos serviços em memória
├── tests/
│   └── GoodHamburger.Tests                --> Testes xUnit para a lógica de negócio
├── docker-compose.yml                     --> Executa a API e o front-end Web juntos
└── .github/workflows/build-and-test.yml   --> Pipeline de CI com GitHub Actions
```

---

## 🚀 Tecnologias Utilizadas

- C#
- .NET 8
- ASP.NET Core Web API
- Blazor WebAssembly (front-end bônus)
- Cache em memória (IMemoryCache)
- xUnit (testes)
- Swagger / Swashbuckle
- Docker + Docker Compose
- GitHub Actions (CI)

---

## 💻 Como Executar

### Requisitos

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- [Docker](https://www.docker.com/)

### 1. Clone o repositório
```bash
git clone https://github.com/louresb/GoodHamburgerAPI.git
cd GoodHamburgerAPI
```

### 2. Execute com Docker Compose
```bash
docker compose up --build
```

### 3. Acesse a aplicação
- **Documentação da API no Swagger**: http://localhost:8080/swagger
- **Front-end (Blazor)**: http://localhost:5173/

---

## 🧪 Testes

Os testes unitários são escritos usando xUnit e cobrem regras de negócio importantes, como:

- Cálculo de descontos
- Validação dos limites de itens
- Rejeição de itens duplicados

Para executar os testes:
```bash
cd tests/GoodHamburger.Tests
dotnet test
```

---

## 🎨 Bônus: Front-end Web (Blazor)

Foi criado um front-end opcional usando **Blazor WebAssembly** para melhorar a apresentação e a usabilidade da solução.

### Páginas Implementadas

| Página             | Descrição                                |
|--------------------|------------------------------------------|
| `/place-order`     | Enviar um novo pedido                    |
| `/orders`          | Visualizar todos os pedidos              |
| `/orders/edit/{id}`| Editar um pedido existente               |
| `/orders/details/{id}` | Visualizar os detalhes completos do pedido |

O front-end se comunica com a API usando `HttpClient` por meio da porta da API exposta pelo Docker Compose.

---

## 📌 Destaques

- Arquitetura limpa em camadas (API / Domain / Infra)
- CRUD completo de pedidos com aplicação das regras de negócio
- API testada via Swagger e Postman
- Front-end adicional em Blazor para visualizar a solução
- Pipeline de CI para a API, o front-end Blazor e os testes
- Totalmente conteinerizado com Docker para testes locais e apresentação

---

### ✅ Notas Finais

- Este repositório é preservado como um desafio técnico concluído e reflete seus requisitos originais.
- O front-end opcional estende a API exigida com uma interface simples para exercitar o fluxo de pedidos.
