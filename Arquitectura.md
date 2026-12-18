# Arquitectura del sistema

## 1. Descripción general

Quíbar implementa una arquitectura de tres capas bajo un enfoque Local First, diseñada para mantener las funcionalidades principales del sistema en entornos con conectividad limitada.

La solución separa la presentación, la lógica de negocio y la persistencia de datos, facilitando el mantenimiento, las pruebas y la incorporación de nuevas funcionalidades.

La infraestructura utiliza Docker Compose para gestionar los servicios necesarios para su funcionamiento.

## 2. Arquitectura de tres capas

```mermaid
flowchart TB
    subgraph P["Capa de presentación"]
        A[Interfaz del visitante]
        B[Panel administrativo]
        C[React + TypeScript + Vite]
        A --> C
        B --> C
    end

    subgraph N["Capa de lógica de negocio"]
        D[Nginx]
        E[Python + FastAPI]
        F[Gestión del catálogo]
        G[Autenticación y autorización]
        H[Asistente conversacional]
        I[Gestión de rutas]
        J[Analítica y auditoría]
        D --> E
        E --> F
        E --> G
        E --> H
        E --> I
        E --> J
    end

    subgraph BD["Capa de persistencia"]
        K[SQLAlchemy]
        L[(SQLite)]
        M[Archivos multimedia]
        O[Cartografía MBTiles]
        K --> L
    end

    C -->|HTTP / JSON| D
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    F --> M
    I --> O
```

### 2.1 Capa de presentación (Frontend)

Corresponde a la interfaz gráfica con la que interactúan los visitantes y los usuarios administrativos.

| Tecnología | Función |
|---|---|
| React 19 | Construcción de interfaces mediante componentes reutilizables. |
| TypeScript | Tipado estático y detección de errores durante el desarrollo. |
| Vite | Entorno de desarrollo y compilación del frontend. |
| Leaflet | Visualización de mapas interactivos. |
| CSS | Diseño visual y adaptación a pantallas táctiles. |

Principales responsabilidades:

- Presentar el catálogo de emprendimientos.
- Visualizar comercios y atractivos turísticos.
- Gestionar la interacción con el asistente.
- Mostrar recorridos y recomendaciones.
- Generar códigos QR.
- Proporcionar una interfaz de administración.

### 2.2 Capa de lógica de negocio (Backend)

Implementada mediante Python y FastAPI, concentra las reglas de negocio y permite la comunicación entre la interfaz, la base de datos y los servicios especializados.

| Tecnología | Función |
|---|---|
| Python | Lenguaje de programación del backend. |
| FastAPI | Construcción de la API REST. |
| Pydantic | Validación de datos y solicitudes. |
| SQLAlchemy | Interacción con la base de datos mediante un ORM. |
| Argon2id | Almacenamiento seguro de contraseñas mediante hashing. |
| Nginx | Proxy inverso para el acceso a la aplicación. |

Principales responsabilidades:

- Validar solicitudes HTTP.
- Aplicar reglas de negocio.
- Gestionar autenticación y permisos.
- Controlar la publicación de fichas comerciales.
- Coordinar el asistente conversacional.
- Gestionar solicitudes de rutas.
- Registrar eventos de uso y auditoría.

### 2.3 Capa de persistencia

Responsable del almacenamiento y recuperación de la información.

| Componente | Función |
|---|---|
| SQLite | Base de datos relacional local. |
| Alembic | Gestión de migraciones del esquema. |
| FTS5 | Búsqueda de texto completo. |
| MBTiles | Almacenamiento de cartografía local. |
| Volúmenes Docker | Persistencia de archivos y datos operacionales. |

La elección de SQLite permite ejecutar el sistema sin instalar un servidor de base de datos independiente.

## 3. Arquitectura de servicios

Quíbar integra servicios especializados que colaboran con la aplicación principal.

```mermaid
flowchart TD
    A[Visitante o administrador] --> B[Navegador]
    B --> C[Nginx]
    C --> D[FastAPI]

    D --> E[(SQLite)]
    D --> F[Catálogo y archivos multimedia]
    D --> G[Valhalla]
    D --> H[Piper TTS]
    D --> I[Ollama]
    D --> J[Cartografía MBTiles]

    I --> K[Qwen 3]
    G --> L[Red vial OpenStreetMap]

    D -.-> M[OpenRouter opcional]
    D -.-> N[Open-Meteo]

    B -.-> O[Google Maps mediante QR]
```

Las conexiones discontinuas representan integraciones externas u opcionales.

## 4. Infraestructura Docker

Docker permite empaquetar las dependencias del sistema y facilitar su instalación en diferentes equipos.

Docker Compose permite definir, configurar y coordinar los servicios mediante archivos YAML.

### Servicios principales

| Servicio | Responsabilidad |
|---|---|
| `app` | Ejecuta el backend FastAPI y sirve la interfaz compilada. |
| `nginx` | Gestiona el acceso HTTP como proxy inverso. |
| `maintenance` | Ejecuta tareas de mantenimiento. |
| `routing` | Proporciona el motor de enrutamiento Valhalla. |
| `speech` | Proporciona síntesis de voz mediante Piper. |
| `ollama` | Ejecuta modelos de inteligencia artificial cuando se utiliza el modo Docker. |
| `model-init` | Prepara el modelo de inteligencia artificial. |
| `tools` | Permite ejecutar operaciones auxiliares y administrativas. |
| `web` | Ejecuta Vite durante el desarrollo. |

Los servicios disponibles dependen del entorno y de los perfiles activados.

### Persistencia de datos

| Volumen | Contenido |
|---|---|
| `state` | Base de datos, imágenes, cartografía y red vial. |
| `models` | Modelos de inteligencia artificial de Ollama en Docker. |
| `voices` | Recursos de síntesis de voz. |
| `socket` | Comunicación interna entre Nginx y la aplicación. |

Los volúmenes permiten conservar los datos operacionales al recrear los contenedores, siempre que se mantengan los volúmenes correspondientes.

## 5. Estructura del repositorio

```text
quibar/
├── .github/
│   └── workflows/
├── analytics/
├── app/
├── backend/
│   └── migrations/
├── components/
│   └── ui/
├── data/
├── docs/
├── lib/
├── ops/
│   ├── deploy/
│   ├── docker/
│   ├── kiosk/
│   ├── maps/
│   ├── routing/
│   ├── speech/
│   └── systemd/
├── public/
│   ├── brand/
│   ├── icons/
│   └── quibar/
├── vendor/
├── Dockerfile
├── compose.yaml
├── compose.dev.yaml
├── compose.prod.yaml
├── compose.native-linux.yaml
├── alembic.ini
├── package.json
├── package-lock.json
├── tsconfig.json
├── vite.config.ts
├── vitest.config.ts
├── quibar
├── quibar.cmd
└── README.md
```

### Descripción de las carpetas

| Carpeta | Responsabilidad |
|---|---|
| `.github/` | Automatización de pruebas y publicación de imágenes mediante GitHub Actions. |
| `analytics/` | Herramientas complementarias de análisis y generación de datos. |
| `app/` | Código fuente de la interfaz pública y administrativa. |
| `backend/` | API, reglas de negocio, seguridad y persistencia. |
| `backend/migrations/` | Versionamiento del esquema de la base de datos. |
| `components/ui/` | Componentes visuales reutilizables. |
| `data/` | Catálogo inicial, manifiestos y recursos de importación. |
| `docs/` | Documentación técnica y operativa. |
| `lib/` | Funciones auxiliares y definición de métricas. |
| `ops/` | Instalación, despliegue y operación de servicios. |
| `public/` | Recursos gráficos, identidad visual e iconografía. |
| `vendor/` | Recursos y estilos de terceros incluidos localmente. |

## 6. Principales módulos del frontend

| Archivo | Responsabilidad |
|---|---|
| `main.tsx` | Punto de entrada de React. |
| `page.tsx` | Coordinación de la interfaz del visitante. |
| `admin.tsx` | Panel de administración. |
| `territory-map.tsx` | Visualización del mapa y sus marcadores. |
| `territory-admin.tsx` | Administración de atractivos y ubicación del tótem. |
| `quibar-assistant.tsx` | Interfaz del asistente conversacional. |
| `business-detail.tsx` | Presentación de fichas comerciales. |
| `touch-keyboard.tsx` | Teclado táctil. |
| `weather-card.tsx` | Presentación de información meteorológica. |
| `welcome-screensaver.tsx` | Pantalla de bienvenida. |
| `globals.css` | Estilos globales e identidad visual. |

## 7. Principales módulos del backend

| Archivo | Responsabilidad |
|---|---|
| `app.py` | Aplicación FastAPI y coordinación del asistente. |
| `public.py` | Recursos y operaciones públicas. |
| `admin.py` | Administración y moderación de contenidos. |
| `security.py` | Autenticación, sesiones, roles y protección CSRF. |
| `db.py` | Conexión y consultas a la base de datos. |
| `models.py` | Definición de entidades relacionales. |
| `rag.py` | Recuperación y selección de información relevante. |
| `routes.py` | Cálculo de rutas y recomendaciones de paradas. |
| `territory.py` | Gestión de lugares y configuración territorial. |
| `maps.py` | Gestión de cartografía. |
| `roads.py` | Preparación de recursos de la red vial. |
| `analytics.py` | Registro y procesamiento de métricas. |
| `cli.py` | Interfaz de línea de comandos. |
| `container_ops.py` | Operaciones internas de los contenedores. |
| `angostura_import.py` | Importación de información comercial. |
| `demo_points.py` | Gestión de puntos de demostración. |

## 8. Flujo de comunicación

El frontend se comunica con el backend mediante solicitudes HTTP y recibe información principalmente en formato JSON.

### Ejemplo de consulta del catálogo

```mermaid
sequenceDiagram
    actor V as Visitante
    participant F as React
    participant N as Nginx
    participant B as FastAPI
    participant O as SQLAlchemy
    participant D as SQLite

    V->>F: Explorar lugares
    F->>N: GET /api/quibar/places
    N->>B: Solicitud HTTP
    B->>O: Consultar información pública
    O->>D: Ejecutar consulta
    D-->>O: Registros disponibles
    O-->>B: Entidades
    B-->>N: Respuesta JSON
    N-->>F: Información del catálogo
    F-->>V: Mostrar mapa y lugares
```

El backend controla qué registros pueden publicarse antes de devolver la información al visitante.

## 9. Arquitectura Local First

El diseño prioriza el uso de recursos locales para reducir la dependencia de servicios externos.

### Recursos locales

- Base de datos SQLite.
- Catálogo comercial.
- Fotografías y logotipos.
- Cartografía MBTiles.
- Red vial de Valhalla.
- Modelos de inteligencia artificial mediante Ollama local.
- Síntesis de voz mediante Piper.
- Generación de códigos QR.

### Servicios externos opcionales

- OpenRouter para inferencia mediante modelos externos.
- Open-Meteo para información meteorológica actualizada.
- Google Maps para continuar recorridos desde el teléfono.

## 10. Manejo de fallos

El sistema contempla mecanismos de degradación controlada para mantener disponibles las funcionalidades independientes.

| Fallo | Comportamiento previsto |
|---|---|
| Pérdida de internet | Mantener los servicios locales previamente configurados. |
| Fallo del modelo de IA | Entregar respuestas básicas utilizando el catálogo. |
| Fallo de Valhalla | Informar el problema y conservar la ruta anterior cuando exista. |
| Fallo de Piper | Mantener disponible la información escrita. |
| Servicio meteorológico no disponible | Utilizar el mecanismo de contingencia meteorológica. |
| Ubicación sin verificar | Permitir consultar la ficha sin habilitar el cálculo de ruta. |

## 11. Decisiones arquitectónicas

| Decisión | Justificación |
|---|---|
| Arquitectura de tres capas | Separación de responsabilidades y facilidad de mantenimiento. |
| SQLite | Persistencia local adecuada para el puesto de autoservicio. |
| Docker Compose | Reproducibilidad y gestión de servicios. |
| FastAPI | Desarrollo de una API con validación estructurada. |
| React | Construcción de interfaces interactivas reutilizables. |
| Valhalla | Enrutamiento sobre una red vial local. |
| RAG | Generación de respuestas contextualizadas con información del catálogo. |
| Local First | Continuidad operacional ante conectividad limitada. |

## 12. Referencias del repositorio

- [Código fuente](https://github.com/hcontrerase3-hub/quibar)
- [Frontend](https://github.com/hcontrerase3-hub/quibar/tree/main/app)
- [Backend](https://github.com/hcontrerase3-hub/quibar/tree/main/backend)
- [Infraestructura](https://github.com/hcontrerase3-hub/quibar/tree/main/ops)
- [Documentación](https://github.com/hcontrerase3-hub/quibar/tree/main/docs)
- [Dockerfile](https://github.com/hcontrerase3-hub/quibar/blob/main/Dockerfile)
- [Docker Compose](https://github.com/hcontrerase3-hub/quibar/blob/main/compose.yaml)

---

## Navegación

- [[Home]]
- [[Descripción del proyecto]]
- [[Instalación]]
- [[Base de datos]]
- [[Inteligencia artificial]]
- [[Mapas y rutas]]
- [[Seguridad]]
- [[Pruebas]]
- [[Manuales]]
- [[Equipo]]