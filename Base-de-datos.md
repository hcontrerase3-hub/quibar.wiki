Quíbar utiliza **SQLite** para mantener el catálogo, las cuentas administrativas y las estadísticas en el equipo del tótem. Esto permite consultar las fichas aunque se interrumpa la conexión a internet. El backend accede a los datos mediante **SQLAlchemy** y aplica los cambios de estructura con **Alembic**.

## Modelo entidad-relación

Los diagramas muestran las claves y los atributos principales. El diccionario incluye las 11 tablas definidas en los modelos de SQLAlchemy.

**PK** identifica cada registro, **FK** referencia otra tabla y **UK** indica un valor único. El círculo indica que la relación es opcional y la pata de gallo indica que puede haber varios registros.

### Catálogo comercial

```mermaid
erDiagram
    comuna ||--o{ comercio : agrupa
    rubro ||--o{ comercio : clasifica
    comercio ||--o{ fotografia_comercio : tiene
    comuna {
        int id PK
        string nombre UK
    }
    rubro {
        int id PK
        string nombre UK
        boolean activo
    }
    comercio {
        int id PK
        string public_id UK
        int id_comuna FK
        int id_rubro FK
        string nombre_fantasia
        string estado_moderacion
        boolean location_verified
    }
    fotografia_comercio {
        int id PK
        int id_comercio FK
        string ruta_archivo UK
        int orden
        boolean es_portada
    }
```

Cada comercio pertenece a una comuna y a un rubro. Ambos pueden agrupar cero o más comercios. Una ficha admite varias fotografías y cada fotografía pertenece a una sola ficha.

### Administración, auditoría y métricas

```mermaid
erDiagram
    usuario_admin ||--o{ sesion_admin : inicia
    usuario_admin ||--o{ registro_auditoria : genera
    comercio |o--o{ registro_auditoria : referencia
    comercio |o--o{ metrica_evento : referencia
    usuario_admin {
        int id PK
        string correo_institucional UK
        string rol
    }
    sesion_admin {
        string token_hash PK
        int id_usuario FK
        float vence
    }
    registro_auditoria {
        int id PK
        int id_usuario FK
        int id_comercio FK "Opcional"
        string tipo_operacion
    }
    comercio {
        int id PK
        string public_id UK
    }
    metrica_evento {
        int id PK
        int id_comercio FK "Opcional"
        string session_hash "Opcional"
        string tipo_evento
    }
```

Cada sesión administrativa y cada registro de auditoría corresponden a un usuario. La referencia al comercio es opcional en la auditoría y en las métricas. Por ejemplo, un reinicio por inactividad puede registrarse sin asociarlo a una ficha.

Tres tablas carecen de claves foráneas declaradas. La aplicación puede vincular `sesion_visitante` con eventos mediante `session_hash`. La tabla `punto_interes` guarda la comuna como texto en `commune` y `totem` conserva el punto de partida de las rutas.

## Diccionario de datos

### Catálogo y territorio

| Tabla | Función | Columnas |
|---|---|---|
| `comuna` | División territorial de los comercios. | `id`, `nombre`, `provincia`, `region` |
| `rubro` | Categoría comercial y estado de publicación del rubro. | `id`, `nombre`, `icono`, `descripcion`, `activo` |
| `comercio` | Ficha comercial, ubicación y estado de moderación. | `id`, `public_id`, `id_comuna`, `id_rubro`, `nombre_fantasia`, `razon_social`, `rut_contribuyente`, `resumen`, `descripcion`, `direccion_texto`, `latitud`, `longitud`, `telefono_whatsapp`, `horario_atencion`, `estado_moderacion`, `destacado`, `demo`, `sector`, `location_source`, `location_verified`, `ofertas`, `keywords`, `visual`, `logo_archivo`, `fecha_registro`, `fecha_actualizacion` |
| `fotografia_comercio` | Referencia al archivo, posición y portada. | `id`, `id_comercio`, `ruta_archivo`, `orden`, `es_portada`, `texto_alt` |
| `punto_interes` | Atractivos del circuito y verificación del acceso. | `id`, `name`, `category`, `commune`, `sector`, `description`, `latitude`, `longitude`, `access`, `hours`, `source`, `access_verified`, `status`, `demo` |
| `totem` | Ubicación del equipo y fuente de verificación. | `id`, `name`, `latitude`, `longitude`, `source`, `verified` |

### Administración y uso del tótem

| Tabla | Función | Columnas |
|---|---|---|
| `usuario_admin` | Cuentas, roles y credenciales protegidas mediante hash. | `id`, `nombre_completo`, `correo_institucional`, `password_hash`, `rol`, `activo`, `ultimo_acceso` |
| `sesion_admin` | Sesiones administrativas, protección CSRF y vencimiento. | `token_hash`, `id_usuario`, `csrf`, `vence` |
| `registro_auditoria` | Acciones administrativas y responsable de cada cambio. | `id`, `id_usuario`, `id_comercio`, `tipo_operacion`, `detalle_json`, `ip_origen`, `fecha_hora` |
| `sesion_visitante` | Actividad de una sesión anónima y motivo de cierre. | `id`, `session_hash`, `fecha_inicio`, `fecha_ultimo_evento`, `cantidad_interacciones`, `motivo_cierre`, `sincronizada_mysql` |
| `metrica_evento` | Interacciones, tiempos de respuesta y resultados. | `id`, `id_comercio`, `session_hash`, `place_key`, `tipo_evento`, `panel`, `modo_ia`, `perfil_ruta`, `latencia_ms`, `exito`, `detalle_operativo`, `sincronizada_mysql`, `fecha_hora` |

## Integridad y normalización

- **Normalización.** Los nombres de comunas y rubros se mantienen en sus propias tablas. Si cambia el nombre de un rubro, basta con modificar un registro. Las fotografías se guardan en filas separadas para evitar columnas repetidas como `foto_1` y `foto_2`.
- **Datos variables.** La ficha guarda la lista de ofertas en JSON. La auditoría y las métricas también usan JSON para detalles que varían según la operación.
- **Integridad referencial.** SQLite activa `PRAGMA foreign_keys=ON`. Una ficha con un identificador de comuna inexistente incumple esta restricción.
- **Moderación.** Los estados admitidos son `Pendiente`, `Aprobado` y `Suspendido`. Suspender una ficha conserva sus datos y permite revisarla posteriormente.
- **Trazabilidad.** Dos disparadores impiden actualizar o eliminar filas de `registro_auditoria`. Las métricas del visitante se registran por separado. El evento `QR_MOSTRADO` indica que el tótem mostró el código. El escaneo desde el celular queda fuera de esa medición.

## Cómo se seleccionan las fichas públicas

La siguiente consulta de ejemplo devuelve comercios aprobados cuyo rubro está activo.

```sql
SELECT c.public_id, c.nombre_fantasia,
       co.nombre AS comuna, r.nombre AS rubro
FROM comercio AS c
JOIN comuna AS co ON co.id = c.id_comuna
JOIN rubro AS r ON r.id = c.id_rubro
WHERE c.estado_moderacion = 'Aprobado'
  AND r.activo = 1
ORDER BY c.nombre_fantasia;
```

**Publicar una ficha y habilitar una ruta son decisiones distintas.** Un comercio puede aparecer en el catálogo sin coordenadas verificadas. Para ofrecer una ruta, Quíbar comprueba además la ubicación y su fuente de verificación.

### Búsqueda de texto completo

La tabla virtual `comercio_fts` utiliza SQLite FTS5 para buscar en el nombre comercial, el resumen, la descripción, las palabras clave y las ofertas. Tres disparadores mantienen el índice sincronizado al insertar, actualizar o eliminar fichas. El backend ordena las coincidencias con BM25 y filtra los resultados por aprobación y rubro activo antes de utilizarlos como contexto del asistente.

## Migraciones y respaldo

Al inicializar la base, el backend ejecuta `command.upgrade(config, "head")` para aplicar las migraciones pendientes en orden.

| Revisión | Cambio |
|---|---|
| `0001_stack` | Crea el esquema relacional y migra el catálogo original. |
| `0002_search` | Incorpora FTS5 y los disparadores de sincronización. |
| `0003_territory` | Incorpora información territorial, atractivos y ubicación del tótem. |
| `0004_demo_interests` | Permite identificar atractivos de demostración. |
| `0005_business_logo` | Añade un logotipo opcional a cada comercio. |
| `0006_analytics_telemetry` | Amplía las métricas e incorpora sesiones de visitantes. |

En Docker, la base se guarda en el volumen persistente en `/state/quibar.sqlite3`. Antes de actualizar una instalación con datos, ejecuta desde la raíz del proyecto el comando correspondiente al entorno.

```bash
# Producción
./quibar respaldo

# Desarrollo
./quibar --dev respaldo
```

El respaldo incluye la base SQLite, los archivos multimedia, los mapas MBTiles y los datos de enrutamiento. Mantén los respaldos fuera del repositorio.

## Código de referencia

Versión documentada [`255775e`](https://github.com/hcontrerase3-hub/quibar/commit/255775e6122aa46035bf79773f90fb2cb63774fd).

- [Modelos y relaciones](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/models.py)
- [Conexión, inicialización y búsqueda](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/db.py)
- [Migraciones de Alembic](https://github.com/hcontrerase3-hub/quibar/tree/255775e6122aa46035bf79773f90fb2cb63774fd/backend/migrations/versions)
- [Operación y respaldos en Docker](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/docs/docker.md)

---

[[Home]] · [[Descripción del proyecto]] · [[Arquitectura]] · [[Instalación]] · [[Inteligencia artificial]] · [[Mapas y rutas]] · [[Seguridad]] · [[Pruebas]] · [[Manuales]] · [[Equipo]]
