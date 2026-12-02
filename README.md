# BackedTogether (DonateloPlus): plataforma solidaria

Plataforma web que conecta a personas que necesitan apoyo económico para afrontar deudas con personas, empresas y fundaciones que aportan de forma voluntaria. Pone el foco en la **seguridad, la verificación de identidad y la protección de datos personales**, porque trata información delicada.

> **El código es privado.** Este repositorio muestra qué hace la plataforma, cómo está construida y algunas pantallas. Puedo enseñar el código en un proceso de selección.
>
> **Estado:** fase 1 (identidad y solicitudes) en entorno de demostración. No mueve dinero ni recibe datos personales reales.

## Qué incluye (fase 1)

- **Identidad y sesiones con Keycloak:** inicio de sesión con OpenID Connect y **segundo factor (TOTP)** para los roles de moderación y verificación.
- **Roles separados:** miembro, moderación y verificación, cada uno con sus permisos.
- **Solicitudes de apoyo** con un asistente por pasos y un flujo de moderación antes de publicarse.
- **Detector de datos personales:** señala cuándo un texto que se va a publicar incluye teléfonos u otros datos que no deberían exponerse, sin enviar nada a servicios externos.
- **Auditoría** de las operaciones sensibles.

## Arquitectura

```mermaid
flowchart LR
    nav["🌐 Navegador<br/>Angular 22"]

    subgraph api["API · Java 21 · Quarkus 3 · monolito modular"]
        direction TB
        ident["identidad<br/>sesión OIDC, roles, AAL2"]
        sol["solicitudes<br/>asistente y máquina de estados"]
        mod["moderacion<br/>cola, decisiones, comprobaciones"]
        det["detector de datos personales"]
        aud["auditoria"]
        ident --> sol
        mod --> sol
        sol --> det
        sol --> aud
        mod --> aud
    end

    nav -- "/api con cookie de sesión" --> ident
    nav -. "login y segundo factor" .-> kc["Keycloak<br/>OIDC · PKCE · TOTP"]
    ident -- "intercambia el código<br/>por tokens" --> kc
    sol --> db[("PostgreSQL<br/>Flyway")]
    mod --> db
```

El backend actúa como cliente OIDC (*web-app* con PKCE): los tokens se quedan en el servidor y el navegador solo guarda una cookie de sesión. Los módulos se comunican a través de sus paquetes `api`, y pruebas de ArchUnit impiden que uno dependa del interior de otro o que aparezcan ciclos.

### Segundo factor solo cuando hace falta

```mermaid
sequenceDiagram
    autonumber
    participant M as Moderador
    participant A as API
    participant K as Keycloak

    M->>A: Abre la cola de moderación
    A->>A: ¿El token tiene acr de segundo factor?
    A-->>M: 401 AAL2_REQUERIDO
    M->>A: Confirmar mi identidad
    A->>K: Nueva autenticación con acr_values
    K->>M: Pide el código TOTP
    M->>K: Código de 6 dígitos
    K-->>A: Token con acr de segundo factor
    A-->>M: Cola de solicitudes por revisar
    Note over A: Cada operación vuelve a comprobar el acr<br/>del token firmado, no un parámetro de la URL
```

### Vida de una solicitud

```mermaid
stateDiagram-v2
    direction LR
    [*] --> BORRADOR
    BORRADOR --> EN_REVISION: enviar a revisión
    EN_REVISION --> REQUIERE_INFORMACION
    REQUIERE_INFORMACION --> EN_REVISION
    EN_REVISION --> PUBLICADA: aprobada
    EN_REVISION --> RECHAZADA
    RECHAZADA --> EN_REVISION: corregida
    PUBLICADA --> PAUSADA
    PAUSADA --> PUBLICADA
    PAUSADA --> RECHAZADA
    PUBLICADA --> META_ALCANZADA
    META_ALCANZADA --> PUBLICADA
    META_ALCANZADA --> PAUSADA
    PUBLICADA --> CERRADA
    PAUSADA --> CERRADA
    META_ALCANZADA --> CERRADA
    EN_REVISION --> RETIRADA
    REQUIERE_INFORMACION --> RETIRADA
    PUBLICADA --> RETIRADA
    PAUSADA --> RETIRADA
    CERRADA --> RETIRADA
    RETIRADA --> [*]
```

La API solo permite estas transiciones; cualquier otra responde `409`. Un visitante solo puede ver solicitudes publicadas, pausadas, con la meta alcanzada o cerradas; el resto responde `404`, para no revelar ni que existen.

| Parte | Tecnología |
|---|---|
| Backend | Java 21, Quarkus 3, monolito modular (identidad, solicitudes, moderación, auditoría) |
| API | Diseño contract-first con OpenAPI como fuente de verdad |
| Frontend | Angular 22, TypeScript, pruebas de extremo a extremo |
| Identidad | Keycloak con OpenID Connect, PKCE y TOTP |
| Datos | PostgreSQL con migraciones Flyway |
| Calidad | Verificación automatizada de backend, contraste, unitarias, compilación y navegador; decisiones documentadas en ADR |

## Pantallas

Capturas del entorno de demostración, con cuentas y datos ficticios.

| | |
|---|---|
| ![Inicio](capturas/01-inicio.png) **Inicio:** qué hace la plataforma y qué no garantiza | ![Explorar](capturas/02-explorar.png) **Explorar** solicitudes publicadas |
| ![Solicitud pública](capturas/03-solicitud-publica.png) **Solicitud pública:** progreso, historia y uso de los fondos | ![Crear solicitud](capturas/04-crear-solicitud.png) **Asistente para crear una solicitud:** deuda, meta y uso de los fondos |
| ![Privacidad](capturas/05-privacidad.png) **Privacidad:** la persona decide qué se publica | ![Vista previa](capturas/06-vista-previa.png) **Vista previa** tal como la verá el público |
| ![Segundo factor](capturas/07-segundo-factor.png) **Segundo factor en Keycloak** antes de entrar a moderación | ![Cola de moderación](capturas/08-moderacion-cola.png) **Cola de moderación** ordenada por antigüedad |

**Revisión de un caso:** la decisión exige una regla de la lista y un motivo, y queda auditada.

![Caso de moderación](capturas/09-moderacion-caso.png)

## Contacto

[LinkedIn](https://www.linkedin.com/in/christian-quinde-t-87767147) · [Portafolio](https://ingdevcq.github.io/portfolio/)
