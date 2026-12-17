# Clean Architecture Web Showcase (`ZennOn.app` / `BfriendsOn.app` — Case Study)

> **Estudio de Arquitectura de Software** que documenta los principios de **Arquitectura Limpia (Clean Architecture)**, modelado de datos, desacoplamiento de capas y privacidad por diseño aplicados en plataformas web modernas orientadas a bienestar y gestión emocional.

*(Nota: el código fuente productivo de las aplicaciones permanece en repositorios privados; este repositorio público documenta el diseño arquitectónico, decisiones técnicas y estructura de capas verificable para equipos de ingeniería).*

---

## 1. Arquitectura de Capas (Clean Architecture)

```mermaid
flowchart TD
    UI["Front-End SPA (React / Vue · UI Minimalista)"] --> API["Capa de Presentación / API RESTful"]
    API --> UC["Capa de Aplicación (Casos de Uso & Validación)"]
    UC --> DOM["Núcleo de Dominio (Entidades & Reglas de Negocio)"]
    UC --> PORT["Interfaces / Puertos de Repositorio"]
    INFRA["Infraestructura (PostgreSQL / ORM / Auth / Notificaciones)"] -.-> PORT
```

### Por qué esta separación
- **Independencia del framework:** la lógica de negocio (flujos de usuario, reglas de estado y validaciones) no depende de React, Vue ni de un ORM específico.
- **Testabilidad:** los casos de uso se prueban con repositorios en memoria sin levantar base de datos.
- **Evolución segura:** permite migrar proveedores de almacenamiento, autenticación o analítica tocando solo la capa de infraestructura.

---

## 2. Estructura de Carpetas de Referencia
```text
app/
├── domain/             # Entidades puras, objetos de valor y reglas de negocio
├── application/        # Casos de uso (CreateEntry, TrackProgress, ExportSummary)
├── infrastructure/     # Repositorios SQL/PostgreSQL, clientes externos, Docker
├── interfaces/         # Controladores HTTP / API RESTful, DTOs y middleware
└── tests/              # Pruebas unitarias de dominio + integración de API
```

---

## 3. Decisiones Técnicas Clave (ADRs)
Consulta el detalle de decisiones arquitectónicas en [docs/architecture-decisions.md](docs/architecture-decisions.md):
1. **ADR-001:** Separación estricta de Dominio vs. Infraestructura para mantenibilidad a largo plazo.
2. **ADR-002:** Diseño de base de datos relacional normalizada con trazabilidad y privacidad por diseño.
3. **ADR-003:** Contenerización con Docker para paridad total entre desarrollo local y producción.

---

📫 **Autor:** Norman Fernando Avendaño Cubillos · [LinkedIn](https://www.linkedin.com/in/norman-avendano/)
