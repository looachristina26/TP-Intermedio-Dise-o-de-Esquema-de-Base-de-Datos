# TP Intermedio – Diseño de Esquema de Base de Datos

Alumna: Lorrayne Cristina Luiz Silva 
**Curso:** Backend Developer – Centro de e-Learning UTN BA
**Proyecto:** Plataforma de gestión de eventos
**Base de datos:** MongoDB

---

## 1. Elección del dominio

Aplicación para **publicar, descubrir y registrarse a eventos** (conferencias, festivales, ferias, actividades deportivas). La usan **organizadores** (crean y gestionan eventos), **asistentes** (se inscriben) y **administradores** (gestionan categorías y moderan contenido).

### Mapeo a las entidades obligatorias

| Rol en la consigna | Colección | Descripción |
|---|---|---|
| Usuarios | `users` | Personas que usan el sistema; el campo `role` diferencia `admin`, `organizador` y `asistente`. |
| Entidad Principal | `events` | El corazón del negocio: lo que la aplicación gestiona. |
| Entidad Referenciada | `categories` | Colección aparte a la que `events` hace referencia (no se embebe). |
| Adicional | `registrations` | Inscripción de un usuario a un evento (relación N:M resuelta con colección intermedia). |

---

## 2. Diagrama del modelo

```mermaid
erDiagram
    CATEGORIES ||--o{ EVENTS : "clasifica (1:N)"
    USERS ||--o{ EVENTS : "organiza (1:N)"
    USERS ||--o{ REGISTRATIONS : "se inscribe (1:N)"
    EVENTS ||--o{ REGISTRATIONS : "recibe (1:N)"

    USERS {
        ObjectId _id PK
        String firstName
        String lastName
        String email UK
        String passwordHash
        String role "admin | organizador | asistente"
        Boolean isActive
        Date createdAt
        Date updatedAt
    }

    CATEGORIES {
        ObjectId _id PK
        String name UK
        String description
        Boolean isActive
        Date createdAt
        Date updatedAt
    }

    EVENTS {
        ObjectId _id PK
        String title
        String description
        ObjectId category FK "ref: categories"
        ObjectId organizer FK "ref: users"
        Date date
        Object location "embebido: venue, address, city, country"
        Array speakers "embebido: [{ name, bio }]"
        Array tags "[String]"
        Number capacity
        Number price
        Boolean isOnline
        String status "borrador | publicado | cancelado | finalizado"
        Date createdAt
        Date updatedAt
    }

    REGISTRATIONS {
        ObjectId _id PK
        ObjectId event FK "ref: events"
        ObjectId user FK "ref: users"
        Number tickets
        String status "confirmada | cancelada"
        Date registeredAt
    }
```

### Relaciones

| Relación | Cardinalidad | Campo de referencia |
|---|---|---|
| Categoría → Eventos | **1:N** (una categoría tiene muchos eventos; un evento tiene una categoría) | `events.category` |
| Usuario (organizador) → Eventos | **1:N** | `events.organizer` |
| Usuario → Inscripciones | **1:N** | `registrations.user` |
| Evento → Inscripciones | **1:N** | `registrations.event` |
| Usuario ↔ Evento (asistencia) | **N:M**, resuelta con `registrations` | `registrations.user` + `registrations.event` |

### Tipos de datos por colección

**`users`**

| Campo | Tipo | Notas |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `firstName` | String | Obligatorio |
| `lastName` | String | Obligatorio |
| `email` | String | Obligatorio, único, en minúsculas |
| `passwordHash` | String | Obligatorio (se guardará hasheado, nunca en texto plano) |
| `role` | String | Enum: `admin`, `organizador`, `asistente`. Default `asistente` |
| `isActive` | Boolean | Default `true` |
| `createdAt` / `updatedAt` | Date | Timestamps automáticos |

**`categories`**

| Campo | Tipo | Notas |
|---|---|---|
| `_id` | ObjectId | |
| `name` | String | Obligatorio, único |
| `description` | String | Opcional |
| `isActive` | Boolean | Default `true` |
| `createdAt` / `updatedAt` | Date | |

**`events`**

| Campo | Tipo | Notas |
|---|---|---|
| `_id` | ObjectId | |
| `title` | String | Obligatorio |
| `description` | String | Obligatorio |
| `category` | ObjectId | **Referencia a `categories`**, obligatorio |
| `organizer` | ObjectId | **Referencia a `users`**, obligatorio |
| `date` | Date | Fecha y hora de inicio, obligatorio |
| `location` | Object (embebido) | `{ venue: String, address: String, city: String, country: String }` |
| `speakers` | Array de Object (embebido) | `[{ name: String, bio: String }]` |
| `tags` | Array de String | Palabras clave para búsqueda |
| `capacity` | Number | Cupo máximo, obligatorio |
| `price` | Number | 0 = gratuito |
| `isOnline` | Boolean | Default `false` |
| `status` | String | Enum: `borrador`, `publicado`, `cancelado`, `finalizado` |
| `createdAt` / `updatedAt` | Date | |

**`registrations`**

| Campo | Tipo | Notas |
|---|---|---|
| `_id` | ObjectId | |
| `event` | ObjectId | **Referencia a `events`**, obligatorio |
| `user` | ObjectId | **Referencia a `users`**, obligatorio |
| `tickets` | Number | Cantidad de entradas, mínimo 1 |
| `status` | String | Enum: `confirmada`, `cancelada` |
| `registeredAt` | Date | Fecha de la inscripción |

---

## 3. Justificación de embeber vs. referenciar

### 3.1 Por qué `categories` va en una colección aparte (referencia `events.category`)

- **Reutilización:** muchos eventos comparten la misma categoría (decenas de eventos de "Tecnología"). Con una colección aparte, la categoría existe una sola vez.
- **Evitar duplicación:** si se embebiera `{ name, description }` en cada evento, esos datos se repetirían cientos de veces.
- **Independencia de actualización:** si el admin renombra "Tecnología" a "Tecnología e Innovación", se modifica **un único documento** y todos los eventos reflejan el cambio. Con embebido habría que actualizar todos los eventos (`updateMany`) con riesgo de inconsistencias.
- **Ciclo de vida propio:** las categorías las gestiona el admin (alta, baja lógica con `isActive`) y se consultan por sí solas, por ejemplo para armar un filtro en el frontend, sin necesidad de recorrer los eventos.
- **Integridad de datos:** al ser un conjunto controlado, se evitan variantes como "Tecnologia", "tecnología" o "Tech" para lo mismo.

### 3.2 Por qué `organizer` referencia a `users`

El organizador es un usuario del sistema con sus propios datos (email, rol, estado). Duplicarlos en cada evento generaría datos desactualizados si el usuario cambia su información, y además permite consultar "todos los eventos de un organizador" de forma directa.

### 3.3 Por qué `registrations` es una colección aparte

La relación usuario ↔ evento es **N:M**. Embeber un array de asistentes dentro de `events` haría crecer el documento sin límite (riesgo de acercarse al límite de 16 MB de BSON y de degradar el rendimiento). Además, una inscripción tiene datos propios (`tickets`, `status`, `registeredAt`) y se consulta desde ambos lados ("¿quién asiste a este evento?" y "¿a qué eventos asiste este usuario?"), por lo que conviene que sea su propio documento.

### 3.4 Qué se embebe y por qué

| Dato embebido | Por qué se embebe |
|---|---|
| `events.location` (venue, address, city, country) | Es específico de cada evento, **no se reutiliza** como entidad independiente en este modelo y **siempre se lee junto con el evento**. Es un conjunto chico y fijo de campos. |
| `events.speakers` (array de `{ name, bio }`) | Los oradores pertenecen a un único evento, son pocos (acotados) y se muestran siempre junto con el detalle del evento. No hay necesidad de consultarlos de forma independiente. |
| `events.tags` (array de String) | Son valores simples, propios del evento y se leen siempre con él. |

> **Regla aplicada:** se **referencia** cuando el dato se reutiliza, cambia de forma independiente o puede crecer sin límite; se **embebe** cuando el dato es propio del documento padre, acotado y se lee siempre junto con él.

---

## 4. Índices propuestos

| Colección | Índice | Tipo | Para qué sirve |
|---|---|---|---|
| `users` | `{ email: 1 }` | **Único** | Impide registrar dos usuarios con el mismo email y acelera la búsqueda en el login. |
| `users` | `{ role: 1 }` | Simple | Acelera los listados filtrados por rol (por ejemplo, listar organizadores). |
| `categories` | `{ name: 1 }` | **Único** | Evita categorías duplicadas. |
| `events` | `{ category: 1 }` | Simple | Acelera el filtro de eventos por categoría (el más usado en la app). |
| `events` | `{ organizer: 1 }` | Simple | Acelera la consulta "mis eventos" de cada organizador. |
| `events` | `{ status: 1, date: 1 }` | Compuesto | Acelera el listado de eventos publicados ordenados por fecha (próximos eventos). |
| `events` | `{ title: "text", description: "text", tags: "text" }` | Texto | Permite búsqueda por palabras clave en título, descripción y tags. |
| `registrations` | `{ event: 1, user: 1 }` | Compuesto **único** | Evita que un mismo usuario se inscriba dos veces al mismo evento y acelera las consultas por evento. |
| `registrations` | `{ user: 1 }` | Simple | Acelera la consulta "mis inscripciones" de cada usuario. |

---

## 5. Documentos de ejemplo

> **Nota:** los `_id` se muestran como strings de 24 caracteres hexadecimales por legibilidad (en MongoDB son `ObjectId`). Las fechas están en formato ISO 8601. Los `passwordHash` son valores ficticios.
> Convención de IDs: `...0000xx` = users, `...1000xx` = categories, `...2000xx` = events, `...3000xx` = registrations.

### 5.1 Colección `users`

```json
[
  {
    "_id": "665f1a2b3c4d5e6f70000001",
    "firstName": "Lucía",
    "lastName": "Fernández",
    "email": "lucia.fernandez@eventos.com",
    "passwordHash": "$2b$10$abcdefghijklmnopqrstuvAdminHashEjemplo01",
    "role": "admin",
    "isActive": true,
    "createdAt": "2026-01-10T12:00:00.000Z",
    "updatedAt": "2026-01-10T12:00:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f70000002",
    "firstName": "Martín",
    "lastName": "Gómez",
    "email": "martin.gomez@eventos.com",
    "passwordHash": "$2b$10$abcdefghijklmnopqrstuvOrg1HashEjemplo02",
    "role": "organizador",
    "isActive": true,
    "createdAt": "2026-01-15T14:30:00.000Z",
    "updatedAt": "2026-01-15T14:30:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f70000003",
    "firstName": "Camila",
    "lastName": "Rossi",
    "email": "camila.rossi@eventos.com",
    "passwordHash": "$2b$10$abcdefghijklmnopqrstuvOrg2HashEjemplo03",
    "role": "organizador",
    "isActive": true,
    "createdAt": "2026-01-20T09:15:00.000Z",
    "updatedAt": "2026-01-20T09:15:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f70000004",
    "firstName": "Julián",
    "lastName": "Pérez",
    "email": "julian.perez@correo.com",
    "passwordHash": "$2b$10$abcdefghijklmnopqrstuvAsis1HashEjemplo04",
    "role": "asistente",
    "isActive": true,
    "createdAt": "2026-02-01T18:45:00.000Z",
    "updatedAt": "2026-02-01T18:45:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f70000005",
    "firstName": "Sofía",
    "lastName": "Martínez",
    "email": "sofia.martinez@correo.com",
    "passwordHash": "$2b$10$abcdefghijklmnopqrstuvAsis2HashEjemplo05",
    "role": "asistente",
    "isActive": true,
    "createdAt": "2026-02-03T20:10:00.000Z",
    "updatedAt": "2026-02-03T20:10:00.000Z"
  }
]
```

### 5.2 Colección `categories`

```json
[
  {
    "_id": "665f1a2b3c4d5e6f71000001",
    "name": "Tecnología",
    "description": "Conferencias, workshops y meetups de programación e innovación.",
    "isActive": true,
    "createdAt": "2026-01-10T12:05:00.000Z",
    "updatedAt": "2026-01-10T12:05:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f71000002",
    "name": "Música",
    "description": "Festivales, recitales y ciclos musicales.",
    "isActive": true,
    "createdAt": "2026-01-10T12:06:00.000Z",
    "updatedAt": "2026-01-10T12:06:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f71000003",
    "name": "Gastronomía",
    "description": "Ferias, degustaciones y encuentros culinarios.",
    "isActive": true,
    "createdAt": "2026-01-10T12:07:00.000Z",
    "updatedAt": "2026-01-10T12:07:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f71000004",
    "name": "Deportes",
    "description": "Maratones, torneos y actividades al aire libre.",
    "isActive": true,
    "createdAt": "2026-01-10T12:08:00.000Z",
    "updatedAt": "2026-01-10T12:08:00.000Z"
  }
]
```

### 5.3 Colección `events`

```json
[
  {
    "_id": "665f1a2b3c4d5e6f72000001",
    "title": "Buenos Aires Dev Conf 2027",
    "description": "Dos jornadas de charlas sobre backend, bases de datos y arquitectura de software.",
    "category": "665f1a2b3c4d5e6f71000001",
    "organizer": "665f1a2b3c4d5e6f70000002",
    "date": "2027-09-12T13:00:00.000Z",
    "location": {
      "venue": "Centro de Convenciones Norte",
      "address": "Av. del Libertador 5000",
      "city": "Buenos Aires",
      "country": "Argentina"
    },
    "speakers": [
      { "name": "Valeria Ortiz", "bio": "Ingeniera de software especializada en MongoDB." },
      { "name": "Diego Salas", "bio": "Arquitecto backend con foco en APIs REST." }
    ],
    "tags": ["backend", "mongodb", "nodejs", "conferencia"],
    "capacity": 300,
    "price": 15000,
    "isOnline": false,
    "status": "publicado",
    "createdAt": "2026-03-01T10:00:00.000Z",
    "updatedAt": "2026-03-01T10:00:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f72000002",
    "title": "Festival de Jazz en el Parque",
    "description": "Tarde de jazz al aire libre con bandas locales e invitados internacionales.",
    "category": "665f1a2b3c4d5e6f71000002",
    "organizer": "665f1a2b3c4d5e6f70000003",
    "date": "2027-10-03T19:00:00.000Z",
    "location": {
      "venue": "Parque Centenario",
      "address": "Av. Díaz Vélez y Av. Patricias Argentinas",
      "city": "Buenos Aires",
      "country": "Argentina"
    },
    "speakers": [],
    "tags": ["jazz", "música en vivo", "aire libre"],
    "capacity": 1200,
    "price": 8000,
    "isOnline": false,
    "status": "publicado",
    "createdAt": "2026-03-05T11:20:00.000Z",
    "updatedAt": "2026-03-05T11:20:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f72000003",
    "title": "Feria de Sabores Regionales",
    "description": "Más de 60 puestos con comida típica de todas las provincias.",
    "category": "665f1a2b3c4d5e6f71000003",
    "organizer": "665f1a2b3c4d5e6f70000003",
    "date": "2027-11-14T15:00:00.000Z",
    "location": {
      "venue": "Predio Ferial La Rural",
      "address": "Av. Sarmiento 2704",
      "city": "Buenos Aires",
      "country": "Argentina"
    },
    "speakers": [
      { "name": "Chef Andrea Luna", "bio": "Cocinera especialista en cocina regional argentina." }
    ],
    "tags": ["gastronomía", "feria", "cocina regional"],
    "capacity": 2000,
    "price": 0,
    "isOnline": false,
    "status": "publicado",
    "createdAt": "2026-03-10T16:00:00.000Z",
    "updatedAt": "2026-03-10T16:00:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f72000004",
    "title": "Maratón Solidaria 10K",
    "description": "Carrera de 10 km a beneficio de comedores comunitarios.",
    "category": "665f1a2b3c4d5e6f71000004",
    "organizer": "665f1a2b3c4d5e6f70000002",
    "date": "2027-08-23T11:00:00.000Z",
    "location": {
      "venue": "Costanera Sur",
      "address": "Av. Tristán Achával Rodríguez 1550",
      "city": "Buenos Aires",
      "country": "Argentina"
    },
    "speakers": [],
    "tags": ["running", "solidario", "10k"],
    "capacity": 800,
    "price": 5000,
    "isOnline": false,
    "status": "borrador",
    "createdAt": "2026-03-12T09:30:00.000Z",
    "updatedAt": "2026-03-12T09:30:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f72000005",
    "title": "Workshop de APIs con Node.js y Express",
    "description": "Taller práctico online para construir una API REST desde cero.",
    "category": "665f1a2b3c4d5e6f71000001",
    "organizer": "665f1a2b3c4d5e6f70000002",
    "date": "2027-07-18T17:00:00.000Z",
    "location": {
      "venue": "Zoom",
      "address": "https://zoom.us/j/1234567890",
      "city": "Online",
      "country": "Argentina"
    },
    "speakers": [
      { "name": "Diego Salas", "bio": "Arquitecto backend con foco en APIs REST." }
    ],
    "tags": ["nodejs", "express", "workshop", "online"],
    "capacity": 100,
    "price": 3000,
    "isOnline": true,
    "status": "publicado",
    "createdAt": "2026-03-15T13:45:00.000Z",
    "updatedAt": "2026-03-15T13:45:00.000Z"
  }
]
```

### 5.4 Colección `registrations`

```json
[
  {
    "_id": "665f1a2b3c4d5e6f73000001",
    "event": "665f1a2b3c4d5e6f72000001",
    "user": "665f1a2b3c4d5e6f70000004",
    "tickets": 1,
    "status": "confirmada",
    "registeredAt": "2026-04-02T15:20:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f73000002",
    "event": "665f1a2b3c4d5e6f72000001",
    "user": "665f1a2b3c4d5e6f70000005",
    "tickets": 2,
    "status": "confirmada",
    "registeredAt": "2026-04-03T10:05:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f73000003",
    "event": "665f1a2b3c4d5e6f72000002",
    "user": "665f1a2b3c4d5e6f70000004",
    "tickets": 2,
    "status": "confirmada",
    "registeredAt": "2026-04-10T19:40:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f73000004",
    "event": "665f1a2b3c4d5e6f72000003",
    "user": "665f1a2b3c4d5e6f70000005",
    "tickets": 1,
    "status": "confirmada",
    "registeredAt": "2026-04-12T12:00:00.000Z"
  },
  {
    "_id": "665f1a2b3c4d5e6f73000005",
    "event": "665f1a2b3c4d5e6f72000005",
    "user": "665f1a2b3c4d5e6f70000004",
    "tickets": 1,
    "status": "cancelada",
    "registeredAt": "2026-04-15T21:30:00.000Z"
  }
]
```

### 5.5 Verificación de consistencia referencial

| Documento | Campo | Apunta a | Existe |
|---|---|---|---|
| Evento `...72000001` | `category` | `...71000001` (Tecnología) | ✅ |
| Evento `...72000001` | `organizer` | `...70000002` (Martín Gómez) | ✅ |
| Evento `...72000002` | `category` / `organizer` | `...71000002` (Música) / `...70000003` (Camila Rossi) | ✅ |
| Evento `...72000003` | `category` / `organizer` | `...71000003` (Gastronomía) / `...70000003` | ✅ |
| Evento `...72000004` | `category` / `organizer` | `...71000004` (Deportes) / `...70000002` | ✅ |
| Evento `...72000005` | `category` / `organizer` | `...71000001` (Tecnología) / `...70000002` | ✅ |
| Inscripción `...73000001` | `event` / `user` | `...72000001` / `...70000004` | ✅ |
| Inscripción `...73000002` | `event` / `user` | `...72000001` / `...70000005` | ✅ |
| Inscripción `...73000003` | `event` / `user` | `...72000002` / `...70000004` | ✅ |
| Inscripción `...73000004` | `event` / `user` | `...72000003` / `...70000005` | ✅ |
| Inscripción `...73000005` | `event` / `user` | `...72000005` / `...70000004` | ✅ |

Todos los organizadores referenciados tienen `role: "organizador"` y todos los asistentes de las inscripciones tienen `role: "asistente"`.
