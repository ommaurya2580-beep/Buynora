# Buynora — E-commerce Platform

Buynora is a full-stack e-commerce project with a React + TypeScript frontend and a Java/Spring Boot microservices backend. The backend is organised as a Maven multi-module project, with dedicated services for commerce domains and shared platform infrastructure.

> Project status: development project. Check the repository and deployment before assuming every listed service is production-ready.

## Project Components

### Frontend
- React 19
- TypeScript
- Vite
- Redux Toolkit
- TanStack Query
- React Router
- Tailwind CSS

### Backend
- Java 21
- Spring Boot 3.3.x
- Spring Cloud 2023.x
- Maven multi-module build
- Spring Cloud Gateway
- Eureka service discovery
- Spring Cloud Config Server
- OpenAPI / Springdoc dependencies

### Infrastructure and Observability
Repository configuration includes Docker Compose services and observability components such as Prometheus, Grafana and Zipkin. Database services include MySQL and MongoDB; review the current service configuration before running the full stack.

## Architecture Overview

```mermaid
flowchart TD
    Client[React + TypeScript Client] --> Gateway[Spring Cloud API Gateway]
    Gateway --> Eureka[Eureka Discovery]
    Config[Spring Cloud Config Server] --> Services
    Gateway --> Services[Domain Microservices]
    Services --> Auth[Authentication / User]
    Services --> Catalog[Product / Category / Brand / Inventory]
    Services --> Commerce[Cart / Wishlist / Order / Payment]
    Services --> Growth[Coupon / Offer / Review / Campaign]
    Services --> Discovery[Search / Recommendation]
    Services --> Ops[Seller / Admin / Delivery / Media / Analytics / Support]
    Services --> DB[(Configured Databases)]
```

## Backend Modules

The Maven parent project declares the following modules:

- **Platform:** `common-library`, `eureka-server`, `config-server`, `gateway`
- **Identity:** `authentication-service`, `user-service`
- **Catalog:** `product-service`, `category-service`, `brand-service`, `inventory-service`
- **Shopping & fulfilment:** `cart-service`, `wishlist-service`, `order-service`, `payment-service`, `delivery-service`
- **Engagement:** `coupon-service`, `offer-service`, `review-service`, `notification-service`, `campaign-service`
- **Discovery:** `search-service`, `recommendation-service`
- **Operations:** `seller-service`, `admin-service`, `media-service`, `analytics-service`, `support-service`

The module list describes the repository's declared architecture; it should not be interpreted as proof that every workflow is fully implemented.

## Repository Structure

```text
Buynora/
├── src/                         # React + TypeScript frontend
├── buynora-backend/
│   ├── pom.xml                  # Maven parent project
│   ├── common-library/
│   ├── eureka-server/
│   ├── config-server/
│   ├── gateway/
│   ├── authentication-service/
│   ├── user-service/
│   ├── product-service/
│   ├── inventory-service/
│   ├── cart-service/
│   ├── order-service/
│   ├── payment-service/
│   ├── search-service/
│   ├── recommendation-service/
│   ├── ...                      # Additional domain services
│   ├── docker-compose.yml
│   └── docs/architecture.md
└── .github/workflows/           # CI workflow
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ommaurya2580-beep/Buynora.git
cd Buynora
```

### 2. Run the frontend

```bash
npm install
npm run dev
```

The Vite development server prints the local URL in the terminal.

### 3. Build the backend

```bash
cd buynora-backend
mvn clean install
```

Start infrastructure and services only after reviewing the environment configuration and Docker Compose file. The backend is a multi-service system; follow each module's configuration and startup dependencies rather than assuming a single application command starts everything.

## Configuration and Security

- Do not commit `.env`, `.env.*`, passwords, API keys, private keys or production credentials.
- Use a local `.env` file based on a safe `.env.example`.
- Review `buynora-backend/docker-compose.yml` before running it. Replace development-only credentials and avoid exposing database/monitoring ports publicly.
- If a credential has ever been committed, rotate it. Removing it from the latest version does not remove it from Git history.
- Keep production secrets in the deployment platform's secret manager.

## Documentation

- [Backend architecture](buynora-backend/docs/architecture.md)
- [Frontend live deployment](https://buynora.vercel.app)

## Roadmap

- [ ] Document the implemented API routes and request/response examples.
- [ ] Add database relationship diagrams and migration guidance.
- [ ] Add local development profiles and safe example environment files.
- [ ] Add integration tests for core purchase workflows.
- [ ] Document service-by-service startup and health checks.
- [ ] Add screenshots of the current frontend.

## Contributing

Issues and pull requests are welcome. Please include reproduction steps for bugs and tests for behavioural changes.

## Author

**Om Maurya** — [GitHub](https://github.com/ommaurya2580-beep)
