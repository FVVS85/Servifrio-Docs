# 🧊 Sistema de Gestión Operativa y Administrativa - Servifrio

Bienvenido a la documentación oficial del proyecto **Servifrio**. Este documento detalla la arquitectura, el alcance del sistema, sus módulos operativos, esquemas de base de datos y flujos de seguridad.

---

## 📌 1. Descripción General del Proyecto

**Servifrio** es una plataforma web integral diseñada para la gestión operativa, comercial y de recursos humanos de la empresa. El sistema centraliza la administración del personal, el control de tiempos (vacaciones, ausencias, horas extras), la configuración de servicios técnicos, la generación de cotizaciones dinámicas y la auditoría transparente de operaciones.

---

## 🎯 2. Alcance del Sistema

* **Control de Acceso Basado en Permisos (RBAC):** Autorización fina a nivel de permisos de usuario (`hasPermission`), desacoplado de roles estáticos.
* **Seguridad y Sesión Única:** Mecanismo de control de sesión única que previene inicios de sesión concurrentes desde múltiples navegadores o dispositivos.
* **Administración de Personal:** Gestión completa del expediente laboral, estados activo/retiro, fotografías e historial de gestión.
* **Gestión de Tiempo:** Control de acumulación y consumo de días de vacaciones, cálculo de perfiles vacacionales, licencias y registro de horas extras.
* **Cotizaciones y Servicios:** Creación de cotizaciones estructuradas por estación y ubicación con cálculo automático de insumos, mano de obra y exportación a **Excel**.
* **Auditoría Transparente:** Registro automático de auditoría con trazabilidad de cambios por entidad, usuario, fecha y valores modificados.

---

## 🏗️ 3. Arquitectura del Sistema (Diagrama Mermaid)

```mermaid
graph TD
    subgraph Cliente ["Frontend (React 19 + Vite)"]
        UI["Interfaz de Usuario (Bootstrap 5 + Framer Motion)"]
        Router["React Router SPA"]
        State["TanStack React Query + React Hook Form"]
        AuthCtx["Contexto de Autenticación & Permisos"]
    end

    subgraph Servidor ["Backend (Node.js + Express)"]
        AuthMiddleware["Middleware de Autenticación & Sesión Única"]
        Controllers["Controladores API REST"]
        Services["Capa de Lógica de Negocio (Services)"]
        Repos["Repositorios de Datos (Repositories)"]
    end

    subgraph BaseDatos ["Capa de Datos & Almacenamiento"]
        Prisma["ORM Prisma v6"]
        PostgreSQL[("Supabase PostgreSQL")]
        Disk["Servidor de Archivos / Uploadcare CDN"]
    end

    UI --> Router
    Router --> State
    State --> AuthCtx
    AuthCtx -->|HTTP / Cookies JWT| AuthMiddleware
    AuthMiddleware --> Controllers
    Controllers --> Services
    Services --> Repos
    Repos --> Prisma
    Prisma --> PostgreSQL
    Services --> Disk
```

---

## 📦 4. Módulos del Sistema en Detalle

### 🔑 Módulo 1: Seguridad, Autenticación y Sesión Única
* **Autenticación JWT Segura:** Emisión de tokens de acceso seguros con control de expiración.
* **Seguridad de Sesión Única:** Cada inicio de sesión genera un UUID de sesión (`sessionId`). Si el usuario ingresa desde otro dispositivo, la sesión anterior queda invalidada automáticamente al intentar realizar cualquier petición a la API.
* **Gestión de Roles y Permisos:** Matriz dinámica donde los permisos se asignan a roles y los usuarios adquieren facultades operativas de forma granular.

---

### 👥 Módulo 2: Gestión de Personal (Trabajadores)
* **Expediente Completo:** Registro de cédula, nombres, apellidos, contacto, dirección y fotografía pública/física.
* **Control de Estado:** Transiciones entre estado `ACTIVO` y `INACTIVO` con registro de fecha y motivo de retiro.
* **Restricción de Acceso:** Los usuarios con perfil técnico tienen acceso delimitado únicamente a su propio expediente de trabajador.

---

### ⏱️ Módulo 3: Gestión de Tiempo (Vacaciones, Ausencias y Horas Extras)
* **Perfil Vacacional:** Cálculo automático de vacaciones acumuladas y totales en función de la fecha de inicio laboral.
* **Control de Ausencias:** Solicitud y registro de ausencias por concepto de Vacaciones, Enfermedad o Permiso Personal con descuento automático de días.
* **Registro de Horas Extras:** Control cuantitativo de horas suplementarias por fecha y justificación.

---

### 🛠️ Módulo 4: Servicios y Cotizaciones Técnicas
* **Configuración de Servicios:** Administración de catálogos de **Estaciones de Trabajo**, **Ubicaciones** y **Conceptos de Trabajo** (costos de mano de obra y materiales).
* **Generación de Cotizaciones:** Construcción interactiva de órdenes de trabajo con cálculo automático de subtotal, descuentos y montos globales.
* **Exportación de Reportes:** Generación nativa de documentos Excel profesionales mediante la librería `ExcelJS`.

---

### 📜 Módulo 5: Auditoría e Historial de Cambios
* **Trazabilidad Total:** Registro detallado de acciones (`CREATE`, `UPDATE`, `DELETE`) especificando el autor, fecha, entidad, campo modificado, valor anterior y valor nuevo.
* **Consulta de Auditoría:** Vista centralizada con filtros por entidad, usuario o periodo de tiempo.

---

## 📊 5. Diagrama Entidad-Relación (Mermaid ERD)

```mermaid
erDiagram
    TRABAJADOR ||--o| PERFIL_VACACIONAL : "tiene"
    TRABAJADOR ||--o{ AUSENCIA : "registra"
    TRABAJADOR ||--o{ REGISTRO_HORAS_EXTRAS : "registra"
    TRABAJADOR ||--o| USUARIO : "se vincula a"
    
    ROL ||--o{ USUARIO : "asignado a"
    ROL ||--o{ ROL_PERMISO : "posee"
    PERMISO ||--o{ ROL_PERMISO : "pertenece a"
    
    USUARIO ||--o{ HISTORIAL_CAMBIO : "autor de"
    
    ESTACION ||--o{ COTIZACION : "ubicada en"
    UBICACION_TRABAJO ||--o{ COTIZACION : "asignada a"
    COTIZACION ||--o{ ORDEN_TRABAJO : "contiene"
    CONCEPTO_TRABAJO ||--o{ ORDEN_TRABAJO : "se aplica en"

    TRABAJADOR {
        int idTrabajador PK
        string cedula UK
        string primerNombre
        string primerApellido
        string estado
    }

    USUARIO {
        int idUsuario PK
        string username UK
        string email UK
        string sessionId
        boolean isSuperUser
    }

    ROL {
        int idRol PK
        string nombre UK
    }

    PERMISO {
        int idPermiso PK
        string nombre UK
    }

    COTIZACION {
        int idCotizacion PK
        decimal subtotal
        decimal descuento
    }

    CONCEPTO_TRABAJO {
        int idConceptoTrabajo PK
        string codigoReferencia UK
        decimal manoObra
        decimal materiales
    }

    ORDEN_TRABAJO {
        int idOrdenTrabajo PK
        int cantidad
        decimal subtotal
    }
```

---

## 🔄 6. Flujo de Control de Sesión Única (Diagrama de Secuencia Mermaid)

```mermaid
sequenceDiagram
    autonumber
    actor U1 as Usuario (Navegador A)
    actor U2 as Usuario (Navegador B)
    participant API as Backend (Express API)
    participant DB as Base de Datos (PostgreSQL)

    U1->>API: POST /api/auth/login (Credenciales)
    API->>DB: Guarda nuevo sessionId = "UUID-1"
    API-->>U1: Retorna Token JWT (sessionId: "UUID-1")

    U1->>API: GET /api/trabajadores (Token UUID-1)
    API->>DB: Verifica DB.sessionId == "UUID-1" (OK)
    API-->>U1: 200 OK (Datos devueltos)

    U2->>API: POST /api/auth/login (Mismas Credenciales)
    API->>DB: Actualiza sessionId = "UUID-2"
    API-->>U2: Retorna Token JWT (sessionId: "UUID-2")

    U1->>API: GET /api/trabajadores (Token UUID-1)
    API->>DB: Consulta DB.sessionId ("UUID-2")
    Note over API,DB: "UUID-1" != "UUID-2" (Sesión Duplicada)
    API-->>U1: 401 Unauthorized (Sesión invalidada por otro login)
```

---

## 🛠️ 7. Stack Tecnológico Detallado

### Frontend
| Tecnología | Función |
| :--- | :--- |
| **React 19 + Vite** | Framework SPA y empacador de alto rendimiento |
| **TypeScript** | Tipado estricto sin uso de `any` |
| **Bootstrap 5 + Icons** | Diseño responsive y componentes de interfaz |
| **Framer Motion** | Animaciones fluidas en micro-interacciones |
| **TanStack React Query** | Caché, gestión de estado asíncrono y sincronización de consultas (`isFetching`) |
| **PageLoaderContext & `usePageLoader`** | Control síncrono de spinner global retenido durante carga inicial y refetching |
| **React Hook Form + Zod** | Validación y manejo de formularios |

### Backend
| Tecnología | Función |
| :--- | :--- |
| **Node.js + Express** | Servidor de API RESTful |
| **Prisma ORM v6** | Mapeo y consultas a la base de datos PostgreSQL |
| **Supabase (PostgreSQL)** | Base de datos relacional alojada |
| **Bcrypt + JWT** | Hashing de contraseñas y autenticación con tokens |
| **ExcelJS** | Generación de reportes de cotizaciones en Excel |
| **Vitest & Supertest** | Suite de pruebas unitarias e integración |

---

## 🚀 8. Guía de Ejecución Local

### Prerrequisitos
- Node.js (v18 o superior)
- npm o pnpm

### Pasos de Inicio

1. **Configurar el Backend:**
   ```bash
   cd Backend
   npm install
   npx prisma generate
   npm run dev
   ```

2. **Configurar el Frontend:**
   ```bash
   cd Frontend
   npm install
   npm run dev
   ```

---
*Documentación generada oficialmente para el proyecto Servifrio.*


---

## 📸 9. Capturas de Pantalla

### Escritorio (`pc_bp`)
#### Inicio de Sesión (Login)
![Login Escritorio](./assets/login_pc_bp.png)

#### Roles y Permisos
![Roles Escritorio](./assets/roles_pc_bp.png)

#### Gestión de Tiempo
![Gestión de Tiempo Escritorio](./assets/time_pc_bp.png)

### Móvil (`mob_bp`)
#### Gestión de Personal (Trabajadores)
![Trabajadores Móvil](./assets/workers_mob_bp.png)

#### Servicios y Cotizaciones
![Servicios Móvil](./assets/services_mob_bp.png)
