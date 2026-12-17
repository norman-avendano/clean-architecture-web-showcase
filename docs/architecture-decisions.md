# Architecture Decision Records (ADRs) — Clean Architecture Web Showcase

## ADR-001: Adopción de Arquitectura Limpia por Capas
- **Contexto:** Las plataformas de seguimiento y gestión de usuarios evolucionan constantemente en interfaz, reportes y canales de entrada.
- **Decisión:** Desacoplar las reglas de negocio en `domain/` y `application/` mediante interfaces (puertos), manteniendo frameworks y bases de datos en `infrastructure/` e `interfaces/`.
- **Beneficio:** Facilita pruebas unitarias rápidas, reduce el costo de refactorización y evita deuda técnica acoplada a un único framework.

## ADR-002: Privacidad y Modelado Relacional Normalizado
- **Contexto:** Los datos de bienestar y flujos de usuarios requieren integridad estricta y mínimo acceso expuesto.
- **Decisión:** Separar identidad/autenticación de los registros operativos, aplicar normalización relacional en PostgreSQL y exponer únicamente DTOs explícitos en la API RESTful.
- **Beneficio:** Previene fugas accidentales de campos sensibles y mantiene consultas rápidas y predecibles.

## ADR-003: Reproducibilidad de Entornos con Docker
- **Contexto:** Evitar inconsistencias entre entornos de desarrollo, pruebas y despliegue.
- **Decisión:** Empaquetar servicios y dependencias mediante Docker y variables de entorno externas (nunca versionadas en Git).
- **Beneficio:** Onboarding técnico rápido y despliegues consistentes.
