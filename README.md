<img src="assets/eventide-icon.png" alt="Logotipo de Eventide" width="80" align="right">

# Eventide

**Del evento visible a la inscripción.**

Aplicación multiplataforma para la gestión de eventos en un entorno educativo. Centraliza la publicación de actividades, su visibilidad por colectivos y las inscripciones de los usuarios mediante una API REST.

Proyecto académico · Desarrollo de Aplicaciones Multiplataforma

[Repositorio de la API](https://github.com/IvaBagba/Eventide_Api) · [Repositorio de la aplicación](https://github.com/IvaBagba/Eventide_App)

## El problema

No todos los eventos de un centro educativo están dirigidos a todos sus usuarios. Eventide reúne en un único flujo la creación de actividades, su distribución según el colectivo destinatario y la gestión de las listas de inscripción.

La decisión principal del proyecto es centralizar las reglas de visibilidad e inscripción en el backend, de forma que el cliente consulte y gestione los eventos sin reproducir esas reglas como única fuente de decisión.

## Funcionalidades

| Usuario | Administración |
| --- | --- |
| Inicio de sesión con DNI y contraseña | Creación, consulta, edición y eliminación de eventos |
| Consulta de eventos según colectivo y estado | Asignación de colectivos destinatarios |
| Detalle de los eventos disponibles | Gestión del estado del evento y de la apertura de inscripciones |
| Inscripción y baja en eventos | Consulta del conjunto de eventos |

Los colectivos contemplados son ESO, Bachillerato, FP y profesorado, además de la opción `TODOS`. Cada evento incluye fecha, hora, ubicación, descripción, destinatarios y estado.

## Del evento visible a la inscripción

1. El cliente inicia sesión y obtiene los datos del usuario, su rol y sus colectivos.
2. La API devuelve la lista de eventos correspondiente al usuario. Para el rol `USER`, excluye borradores, cancelados y eventos que no coincidan con sus colectivos salvo los destinados a todos.
3. Al solicitar una inscripción, el servicio verifica que el usuario no sea administrador, pueda visualizar el evento y que su estado sea `LISTA_ABIERTA`.
4. La API persiste la relación usuario–evento en PostgreSQL y devuelve el evento actualizado; la aplicación refleja el cambio en pantalla. Si ya existe la inscripción, el servicio devuelve el evento sin repetirla.

Estados del evento: `BORRADOR`, `LISTA_ABIERTA`, `LISTA_CERRADA`, `FINALIZADO` y `CANCELADO`.

## Arquitectura

```mermaid
flowchart TD
    subgraph APP["Eventide App · Kotlin / Compose Multiplatform"]
        UI["Pantallas · Material 3"] --> VM["ViewModels"]
        VM --> HTTP["Ktor Client · DTOs"]
    end
    HTTP <-->|HTTP / JSON| CTRL
    subgraph API["Eventide API · Java / Spring Boot"]
        CTRL["Controladores REST"] --> SVC["Servicios · login, eventos e inscripciones"]
        SVC --> REPO["Repositorios · Spring Data JPA"]
    end
    REPO <--> DB[("PostgreSQL")]
```

- **Cliente:** interfaz compartida con Compose Multiplatform, navegación Voyager, gestión de estado mediante ViewModels y comunicación HTTP con Ktor Client.
- **API:** controladores REST, DTOs, servicios que concentran las reglas de negocio y repositorios de persistencia.
- **Datos:** entidades JPA para usuarios y eventos, con una relación muchos a muchos para representar las inscripciones.

## Tecnologías

| Capa | Stack |
| --- | --- |
| Backend | Java 17 · Spring Boot 4.0.2 · Spring MVC · Spring Data JPA / Hibernate |
| Cliente | Kotlin 2.3.20 · Compose Multiplatform 1.10.3 · Material 3 · Voyager · Ktor Client 3.4.3 |
| Datos | PostgreSQL |
| Integración | REST · JSON · Kotlinx Serialization |
| Construcción y despliegue | Maven · Gradle · Docker Compose · configuración de Railway |

El cliente configura destinos Android, escritorio JVM, iOS y web (JS/Wasm). La configuración de despliegue y los destinos declarados no equivalen a una validación en todos los entornos.

## Repositorios

| Repositorio | Responsabilidad |
| --- | --- |
| [Eventide_Api](https://github.com/IvaBagba/Eventide_Api) | API REST, persistencia, autenticación por credenciales y reglas de negocio. |
| [Eventide_App](https://github.com/IvaBagba/Eventide_App) | Interfaz de usuario, navegación, estado de pantalla e integración con la API. |

Este repositorio es el punto de entrada documental. El código y su evolución permanecen en los dos repositorios originales.

## Roadmap coordinado

La evolución se documenta donde reside el código: [roadmap de la API](https://github.com/IvaBagba/Eventide_Api#roadmap) y [roadmap del cliente](https://github.com/IvaBagba/Eventide_App#roadmap). La primera prioridad compartida es consolidar seguridad, contratos y estabilidad; las nuevas funcionalidades dependen de esa base.

## Estado y alcance

Eventide es un proyecto académico funcional a nivel de implementación. Incorpora validación de credenciales con BCrypt y comprobaciones de rol y visibilidad en los servicios. El modelo de autenticación de sesión y la autorización integral requieren endurecimiento antes de un uso en producción.

No se afirma disponibilidad actual del despliegue ni validación exhaustiva de todas las plataformas.

---

**Ivan Baguena** · [GitHub](https://github.com/IvaBagba)

<img src="assets/pipeline.svg" alt="" width="320">
