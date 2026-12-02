# BackedTogether (DonateloPlus): plataforma solidaria

Plataforma web que conecta a personas que necesitan apoyo económico para afrontar deudas con personas, empresas y fundaciones que aportan de forma voluntaria. Pone el foco en la **seguridad, la verificación de identidad y la protección de datos personales**, porque trata información delicada.

> **El código es privado.** Este repositorio muestra qué hace la plataforma y cómo está construida. Puedo enseñar el código en un proceso de selección.
>
> **Estado:** fase 1 (identidad y solicitudes) en entorno de demostración. No mueve dinero ni recibe datos personales reales.

## Qué incluye (fase 1)

- **Identidad y sesiones con Keycloak:** inicio de sesión con OpenID Connect y **segundo factor (TOTP)** para los roles de moderación y verificación.
- **Roles separados:** miembro, moderación y verificación, cada uno con sus permisos.
- **Solicitudes de apoyo** con un flujo de moderación antes de publicarse.
- **Detector de datos personales:** señala cuándo un texto que se va a publicar incluye teléfonos u otros datos que no deberían exponerse, sin enviar nada a servicios externos.
- **Auditoría** de las operaciones sensibles.

## Arquitectura

```mermaid
flowchart LR
    web["Aplicación web<br/>Angular 22"] --> api["API REST<br/>Java 21 · Quarkus<br/>monolito modular"]
    web --> kc["Keycloak<br/>OIDC + TOTP"]
    api --> kc
    api --> db[("PostgreSQL<br/>Flyway")]
    api --> mail["Correo<br/>(Mailpit en desarrollo)"]
```

| Parte | Tecnología |
|---|---|
| Backend | Java 21, Quarkus 3, monolito modular (identidad, solicitudes, moderación, auditoría) |
| API | Diseño contract-first con OpenAPI como fuente de verdad |
| Frontend | Angular 22, TypeScript, pruebas de extremo a extremo |
| Identidad | Keycloak con OpenID Connect y TOTP |
| Datos | PostgreSQL con migraciones Flyway |
| Calidad | Verificación automatizada de backend, contraste, unitarias, compilación y navegador; decisiones documentadas en ADR |

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
