<div align="center">
 
# 🌾 AgriConnect: A Cloud-Native Microservices Platform
 
**Five domain microservices, an API gateway, service discovery, centralized SSO, and event-driven messaging, all running from a single `docker compose up`.**
 
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud Gateway](https://img.shields.io/badge/Spring%20Cloud-Gateway%20%2B%20Eureka-6DB33F?logo=spring&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-OAuth2%20%2F%20OIDC-4D4D4D?logo=keycloak&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Async%20Messaging-FF6600?logo=rabbitmq&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
 
[Skills Showcase](#-skills-showcase) · [System Design](#-system-design) · [Tech Stack](#-tech-stack) · [Run It](#-run-it-in-one-command) · [Trade-offs](#-honest-trade-offs--what-id-do-next)
 
</div>
 
---
 
## 🎯 What This Project Demonstrates
 
AgriConnect covers the farm-to-table chain: refrigerator inventory, ordering, complaint handling, logistics, and a marketplace. The domain is a vehicle. **The real goal was to build and operate a realistic distributed system** and make deliberate architectural decisions along the way.
 
| Skill area | Evidence in this repo |
|---|---|
| **Microservice architecture** | 5 independently deployable Spring Boot services, each owning its domain and data |
| **API gateway pattern** | Spring Cloud Gateway as the single entry point with path-based routing |
| **Service discovery & load balancing** | Eureka registry with `lb://` routing, so no hard-coded service addresses |
| **Authentication & authorization** | Keycloak with OAuth2 / OpenID Connect, Authorization Code + PKCE, role-aware UI |
| **Event-driven design** | RabbitMQ messaging in the ordering workflow |
| **Containerization & orchestration** | Full-stack Docker Compose with health-check-ordered startup |
| **API design & documentation** | Unified OpenAPI/Swagger UI aggregating all services behind the gateway |
| **Full-stack delivery** | React 19 + Vite frontend with Keycloak integration, served via Nginx |
| **Operational thinking** | Health endpoints, verification scripts, troubleshooting guide, documented limitations |
 
## 🏗️ System Design
 
```
                         ┌────────────────────────────┐
                         │  Keycloak (OIDC) ── PostgreSQL  │
                         └──────────────▲─────────────┘
                                        │ login / tokens (PKCE)
┌─────────┐   ┌──────────────┐   ┌──────┴────────────────────┐
│ Browser │──►│ React + Nginx│──►│ Spring Cloud Gateway :8081 │
└─────────┘   └──────────────┘   └──────┬────────────────────┘
                                        │ lb://SERVICE-NAME
                              ┌─────────▼─────────┐
                              │  Eureka Registry  │◄── services self-register
                              └─────────┬─────────┘
        ┌───────────────┬───────────────┼────────────────┬───────────────┐
        ▼               ▼               ▼                ▼               ▼
  Refrigerator       Ordering      Reclamation       Logistics      Marketplace
     :8083            :8084           :8086            :8087           :8030
                        │
                        └──► RabbitMQ (async messaging)
```
 
### Key design decisions
 
**1. Gateway as the single entry point**
The frontend only ever talks to one address. Routing, API documentation, and (eventually) security policy live in one place instead of being duplicated across five services.
 
**2. Discovery by name, not by address**
Services register with Eureka and are reached through logical names (`lb://ORDERING-SERVICE`). Instances can move, restart, or scale out without any config changes, and the gateway load-balances across them.
 
**3. Database per service**
Each service owns its data store, which keeps domains decoupled and lets each evolve independently. The trade-off (no cross-service joins, eventual consistency) is a deliberate one.
 
**4. Identity as a separate concern**
Authentication is delegated to Keycloak instead of being re-implemented. The SPA uses **Authorization Code with PKCE**, the recommended flow for public browser clients, and roles (`ADMIN`, `USER`, `FARMER`, `TRANSPORTER`) travel in the token to drive UI behavior.
 
**5. Asynchronous messaging for ordering**
RabbitMQ decouples order handling from the request/response cycle, which improves resilience and makes it possible to add consumers later without touching the producer.
 
**6. Dependency-aware startup**
Health checks enforce a sensible boot order: PostgreSQL, then Keycloak, then Eureka and RabbitMQ, then domain services, then the gateway, then the frontend. This avoids the "works on the second try" problem common in multi-container setups.
 
**7. Unified API documentation**
Each service exposes OpenAPI docs, and the gateway proxies them under `/services/{name}/v3/api-docs` so one Swagger UI covers the entire platform and "Try it out" requests flow through the gateway.
 
## 🧱 Tech Stack
 
| Layer | Technology | Why it's here |
|---|---|---|
| **Frontend** | React 19, Vite 7, `keycloak-js` 26, Nginx | Modern SPA with token-based login; Nginx serves the build and proxies API calls |
| **API Gateway** | Spring Cloud Gateway (WebFlux), Spring Security 7 | Reactive, non-blocking routing and the future home of security enforcement |
| **Service Discovery** | Netflix Eureka | Dynamic registration and client-side load balancing |
| **Backend Services** | Java 17, Spring Boot 4.1 | Industry-standard enterprise backend stack |
| **Identity** | Keycloak 26.4, OAuth2 / OIDC | Standards-based SSO and role management |
| **Messaging** | RabbitMQ 4 | Asynchronous, decoupled workflows |
| **Data** | PostgreSQL 16 (Keycloak), H2 (domain services) | Relational persistence; H2 keeps local setup friction-free |
| **DevOps** | Docker, Docker Compose | One-command reproducible environment with health checks |
| **API Docs** | OpenAPI / Swagger UI | Self-documenting, explorable APIs |
 
## 🚀 Run It in One Command
 
**Prerequisite:** Docker with Compose.
 
```bash
git clone https://github.com/Tlili793/agriculture.git
cd agriculture
docker compose up -d --build
```
 
| What | Where |
|---|---|
| 🖥️ App (demo login `demo` / `demo`) | http://localhost:5173 |
| 📚 Unified Swagger UI | http://localhost:8081/swagger-ui.html |
| 🧭 Eureka dashboard | http://localhost:8761 |
| 🔑 Keycloak admin | http://keycloak.localhost:8080/admin |
| 🐇 RabbitMQ management | http://localhost:15672 |
 
> [!WARNING]
> Development defaults only (Keycloak `admin`/`admin`, RabbitMQ `agriculture`/`agriculture`). Replace all credentials and secrets before any real deployment.
 
```bash
docker compose logs -f gateway    # follow logs
docker compose down -v            # stop and wipe all data
```
 
## 🔍 Service Map
 
| Service | Eureka name | Port | Responsibility |
|---|---|---|---|
| Gateway | `GATEWAY` | 8081 | Routing, Swagger aggregation |
| Refrigerator | `REFRIGERATOR-SERVICE` | 8083 | Fruits, vegetables, meals, monthly budgets |
| Ordering | `ORDERING-SERVICE` | 8084 | Orders and order items, RabbitMQ messaging |
| Reclamation | `RECLAMATION-SERVICE` | 8086 | Complaints and status workflow |
| Logistics | `LOGISTICS-SERVICE` | 8087 | Deliveries and warehouses |
| Marketplace | `MARKETPLACE` | 8030 | Listings with owner-only edit/delete |
 
<details>
<summary><b>Gateway routes</b></summary>
 
| Path | Target |
|---|---|
| `/refrigerator/**` | `lb://REFRIGERATOR-SERVICE` |
| `/api/orders/**` | `lb://ORDERING-SERVICE` |
| `/api/reclamations/**` | `lb://RECLAMATION-SERVICE` |
| `/api/logistics/**`, `/api/deliveries/**`, `/api/warehouses/**` | `lb://LOGISTICS-SERVICE` |
| `/api/marketplace/**` | `lb://MARKETPLACE` |
| `/services/{service}/**` | OpenAPI doc proxy with prefix rewrite |
 
</details>
 
<details>
<summary><b>Keycloak setup</b></summary>
 
The `agriculture` realm is imported from `backend/keycloak/realm-export.json` on first start.
 
| Client | Type | Flow |
|---|---|---|
| `react-client` | Public SPA | Authorization Code + PKCE (S256) |
| `gateway-client` | Confidential | Authorization Code |
 
If `keycloak.localhost` doesn't resolve in your browser, add `127.0.0.1 keycloak.localhost` to your hosts file.
 
</details>
 
<details>
<summary><b>Verify the stack</b></summary>
 
```bash
curl -fsS http://localhost:8761/actuator/health
curl -fsS -H 'Accept: application/json' http://localhost:8761/eureka/apps
curl -fsS http://localhost:8080/realms/agriculture/.well-known/openid-configuration
curl -fsS http://localhost:8081/public/hello
```
 
Expected Eureka registrations: `GATEWAY`, `REFRIGERATOR-SERVICE`, `ORDERING-SERVICE`, `RECLAMATION-SERVICE`, `LOGISTICS-SERVICE`, `MARKETPLACE`.
 
</details>
 
## ⚖️ Honest Trade-offs & What I'd Do Next
 
Good engineering means knowing where the edges are. This is a development-stage platform, and here is where I'd take it:
 
| Current state | Why | Next step |
|---|---|---|
| Gateway currently permits all requests; Keycloak/JWT pieces are configured but not wired into the active security chain | Kept open to develop and test services quickly | Enable the resource-server chain, attach JWT and ownership filters, remove blanket `permitAll()` |
| Domain services use H2 | Zero-setup local development | Move to PostgreSQL per service with migrations (Flyway/Liquibase) |
| Ordering data is in-memory | Simplicity during development | Persist to a real database |
| Custom Keycloak roles aren't in the realm export | Roles were created in the live realm | Export roles and assignments so a fresh start is fully reproducible |
| Marketplace `Location` header can expose the internal host behind the gateway | Header isn't rewritten at the gateway | Add a response-header rewrite filter |
| No automated tests or CI | Prioritized architecture first | Add unit and integration tests (Testcontainers) and a GitHub Actions pipeline |
| Secrets live in Compose | Development convenience | Externalize to env files or a secrets manager |
 
## 🛣️ Roadmap
 
- [ ] Gateway-level JWT validation and role-based authorization
- [ ] PostgreSQL per service with schema migrations
- [ ] CI/CD with GitHub Actions
- [ ] Testcontainers-based integration tests
- [ ] Observability: centralized logs, metrics (Prometheus/Grafana), distributed tracing
- [ ] Resilience patterns: circuit breakers, retries, timeouts (Resilience4j)
- [ ] Kubernetes manifests or Helm chart
 
## 📬 About the Author
 
Built by **Tlili** as a hands-on project in distributed systems, security, and cloud-native tooling.
Open to opportunities in **backend / full-stack / cloud engineering**.
 
🔗 [GitHub](https://github.com/Tlili793) · 💼 _add your LinkedIn_ · ✉️ _add your email_
 
---
 
<div align="center">
 
**If this project is useful or interesting, a ⭐ is much appreciated.**
 
</div>
 
