# Instalación y configuración de Quíbar

## 1. Introducción

Esta guía describe el procedimiento para instalar, configurar y ejecutar Quíbar mediante Docker Compose.

El sistema utiliza contenedores para gestionar sus dependencias, facilitar el despliegue y mantener separados los ambientes de producción y desarrollo.

## 2. Requisitos previos

### 2.1 Requisitos de software

| Componente | Requisito |
|---|---|
| Sistema operativo | Windows, macOS o Linux |
| Docker | Docker Desktop o Docker Engine |
| Docker Compose | Versión 2 |
| Git | Para descargar el repositorio |
| Navegador | Compatible con aplicaciones web modernas |
| Internet | Necesario para la instalación inicial |

Con la configuración Docker predeterminada, las dependencias de Node.js, Python y Ollama se gestionan mediante contenedores.

### 2.2 Requisitos de hardware

El equipo debe contar con recursos suficientes para ejecutar la aplicación, los servicios de cartografía, el motor de enrutamiento y el modelo de inteligencia artificial seleccionado.

Para la implementación física del tótem se contemplan los siguientes componentes:

- Computador con capacidad para ejecutar los servicios locales.
- Pantalla táctil de 43 pulgadas con resolución 4K.
- Almacenamiento SSD.
- Sistema de audio.
- Estructura metálica de protección.
- Sistema de alimentación ininterrumpida (UPS).

La configuración predeterminada del modelo Qwen 3 requiere aproximadamente 9,3 GB de almacenamiento para su descarga, además del espacio necesario para las imágenes Docker, cartografía y demás recursos.

La memoria RAM requerida durante la ejecución debe evaluarse según el modelo y el hardware disponible.

## 3. Instalación de dependencias

### Windows y macOS

Descargar e instalar Docker Desktop desde su sitio oficial.

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/downloads)

En Windows, Docker Desktop debe utilizar contenedores Linux.

### Linux

Instalar Docker Engine y el complemento Docker Compose v2 siguiendo la documentación oficial.

- [Instalación de Docker Engine](https://docs.docker.com/engine/install/)

### Verificación

Abrir una terminal y ejecutar:

```bash
git --version
docker version
docker compose version
```

Comprobar que Docker se encuentre iniciado y que los comandos respondan correctamente.

## 4. Descarga del proyecto

Clonar el repositorio oficial de Quíbar.

```bash
git clone https://github.com/hcontrerase3-hub/quibar.git
```

Ingresar al directorio del proyecto.

```bash
cd quibar
```

Para reproducir específicamente la versión correspondiente a la documentación de entrega, ejecutar:

```bash
git checkout --detach 255775e6122aa46035bf79773f90fb2cb63774fd
```

Verificar la revisión instalada.

```bash
git rev-parse HEAD
```

> Si se desea utilizar la versión más reciente de la rama principal, omitir el comando git checkout indicado anteriormente.

## 5. Inicio de la aplicación

Quíbar dispone de lanzadores que automatizan la construcción y ejecución de los servicios.

### macOS y Linux

```bash
./quibar iniciar
```

### Windows PowerShell

```powershell
.\quibar.cmd iniciar
```

### Windows CMD

```cmd
quibar.cmd iniciar
```

Durante el primer arranque se realizan las siguientes operaciones:

1. Creación de la configuración del entorno.
2. Construcción de las imágenes Docker.
3. Instalación de dependencias.
4. Compilación del frontend.
5. Inicialización de la base de datos.
6. Aplicación de migraciones mediante Alembic.
7. Inicio de los servicios de la aplicación.
8. Preparación del modelo de inteligencia artificial.
9. Configuración del primer administrador.

La preparación inicial puede tardar varios minutos dependiendo del hardware y la velocidad de conexión.

Mientras se prepara el modelo de inteligencia artificial, el catálogo y las respuestas básicas pueden permanecer disponibles.

## 6. Flujo de instalación

```mermaid
flowchart TD
    A[Inicio] --> B[Verificar Git y Docker]
    B --> C[Clonar repositorio]
    C --> D[Configurar entorno]
    D --> E[Ejecutar lanzador de Quíbar]
    E --> F[Construir imágenes Docker]
    F --> G[Inicializar base de datos]
    G --> H[Iniciar servicios]
    H --> I[Crear administrador]
    I --> J[Preparar catálogo y recursos territoriales]
    J --> K[Verificar funcionamiento]
    K --> L{¿Pruebas satisfactorias?}
    L -->|Sí| M[Sistema disponible]
    L -->|No| N[Revisar registros y configuración]
    N --> K
```

## 7. Acceso al sistema

Una vez iniciada la aplicación, abrir el navegador e ingresar a las siguientes direcciones.

| Servicio | Dirección predeterminada |
|---|---|
| Interfaz del visitante | http://127.0.0.1:8000/ |
| Panel administrativo | http://127.0.0.1:8000/admin |
| Estado del sistema | http://127.0.0.1:8000/api/quibar/health |
| Catálogo público | http://127.0.0.1:8000/api/quibar/catalog |
| Lugares del circuito | http://127.0.0.1:8000/api/quibar/places |

Las direcciones corresponden a una instalación local con los puertos predeterminados.

### Verificar el estado del sistema

```bash
curl -fsS http://127.0.0.1:8000/api/quibar/health
```

El servicio entrega información sobre:

- Estado de la aplicación.
- Cantidad de fichas aprobadas.
- Modelo de inteligencia artificial configurado.

La respuesta de este servicio debe complementarse con pruebas funcionales del mapa, las rutas, el asistente y la síntesis de voz.

## 8. Creación del administrador

El primer inicio interactivo permite configurar una cuenta administrativa.

Si este procedimiento se omitió, ejecutar:

### macOS y Linux

```bash
./quibar admin
```

### Windows PowerShell

```powershell
.\quibar.cmd admin
```

Completar los datos solicitados por la terminal.

- Nombre completo.
- Correo electrónico institucional.
- Contraseña.

Posteriormente, ingresar al panel administrativo.

```text
http://127.0.0.1:8000/admin
```

El sistema no utiliza credenciales administrativas predeterminadas.

### Restablecimiento de contraseña

```bash
./quibar admin reset-password CORREO
```

Reemplazar `CORREO` por la dirección de la cuenta correspondiente.

> Las credenciales son individuales y deben mantenerse fuera del repositorio y de la documentación pública.

## 9. Configuración de variables de entorno

El lanzador genera automáticamente los archivos de configuración a partir de `docker.env.example`.

| Archivo | Función |
|---|---|
| `docker.env.example` | Plantilla de configuración Docker. |
| `.quibar/production.env` | Configuración de producción local. |
| `.quibar/development.env` | Configuración del entorno de desarrollo. |

### Variables principales

| Variable | Valor predeterminado | Función |
|---|---|---|
| `QUIBAR_PORT` | `8000` | Puerto de producción. |
| `QUIBAR_WEB_PORT` | `3000` | Puerto de Vite en desarrollo. |
| `QUIBAR_MODEL` | `qwen3:14b-q4_K_M` | Modelo utilizado por Ollama. |
| `QUIBAR_MODEL_TIMEOUT` | `6` | Tiempo límite de espera del modelo en segundos. |
| `QUIBAR_OLLAMA_MODE` | `docker` | Modalidad de ejecución de Ollama. |
| `QUIBAR_VOICE` | `es_ES-davefx-medium` | Modelo de voz de Piper. |
| `QUIBAR_WALK_DETOUR_MIN` | `5` | Límite base del desvío peatonal en minutos. |
| `QUIBAR_DRIVE_DETOUR_MIN` | `15` | Límite base del desvío vehicular en minutos. |
| `OPENROUTER_API_KEY` | Sin configurar | Habilita el proveedor externo de inteligencia artificial. |

Después de modificar la configuración, ejecutar nuevamente:

```bash
./quibar iniciar
```

Los archivos de configuración privados no deben incorporarse al control de versiones.

## 10. Configuración de inteligencia artificial

Quíbar admite diferentes modalidades de ejecución del asistente conversacional.

### 10.1 Ollama mediante Docker

Configuración predeterminada para ejecutar el modelo dentro de un contenedor.

```env
QUIBAR_OLLAMA_MODE=docker
QUIBAR_MODEL=qwen3:14b-q4_K_M
OPENROUTER_API_KEY=
```

Consultar el progreso de preparación del modelo:

```bash
./quibar logs model-init
```

### 10.2 Ollama nativo

Permite utilizar una instalación de Ollama disponible directamente en el equipo anfitrión.

```env
QUIBAR_OLLAMA_MODE=native
QUIBAR_MODEL=qwen3:14b-q4_K_M
OPENROUTER_API_KEY=
```

Esta modalidad requiere que Ollama se encuentre instalado y disponible en el equipo.

### 10.3 Ollama remoto

Permite utilizar un servidor privado de inteligencia artificial.

```env
QUIBAR_OLLAMA_MODE=remote
OLLAMA_URL=http://SERVIDOR_PRIVADO:11434
OPENROUTER_API_KEY=
```

Sustituir `SERVIDOR_PRIVADO` por la dirección autorizada del servidor.

### 10.4 OpenRouter

Quíbar también permite utilizar un proveedor externo mediante la configuración de una clave de API.

```env
OPENROUTER_API_KEY=
OPENROUTER_MODEL=openai/gpt-6-luna
```

La clave debe configurarse únicamente en el entorno privado correspondiente.

Cuando `OPENROUTER_API_KEY` contiene una clave, OpenRouter tiene prioridad sobre Ollama.

Esta modalidad requiere conexión a internet y puede generar costos asociados al consumo del servicio.

### 10.5 Selección del proveedor

```mermaid
flowchart TD
    A[Consulta del visitante] --> B[Recuperar información del catálogo]
    B --> C{¿OpenRouter configurado?}
    C -->|Sí| D[Consultar OpenRouter]
    C -->|No| E[Consultar Ollama]
    D --> F{¿Respuesta válida?}
    E --> F
    F -->|Sí| G[Presentar respuesta]
    F -->|No| H[Activar modo básico]
    H --> I[Generar respuesta desde el catálogo]
    I --> G
```

Para operar sin inferencia externa, utilizar Ollama local y mantener vacía la variable `OPENROUTER_API_KEY`.

## 11. Instalación de cartografía

Quíbar utiliza Leaflet para visualizar el mapa y archivos MBTiles para almacenar la cartografía local.

Antes de realizar cambios en una instalación existente, generar un respaldo.

```bash
./quibar respaldo
```

Importar el archivo cartográfico:

```bash
./quibar importar-mapa /ruta/circuito.mbtiles
```

Sustituir la ruta de ejemplo por la ubicación real del archivo.

### Verificaciones

- Comprobar la visualización del mapa.
- Verificar los niveles de acercamiento.
- Confirmar la cobertura del territorio.
- Revisar la posición del tótem.
- Verificar la atribución cartográfica correspondiente.

## 12. Preparación del motor de rutas

Quíbar utiliza Valhalla para calcular recorridos sobre una red vial obtenida desde datos de OpenStreetMap.

La preparación requiere un archivo de extensión `.osm.pbf` que cubra el territorio correspondiente.

```bash
./quibar preparar-rutas /ruta/circuito.osm.pbf
```

Consultar los registros del servicio:

```bash
./quibar logs routing
```

### Diferencia entre cartografía y enrutamiento

| Recurso | Función |
|---|---|
| MBTiles | Representación visual del mapa. |
| OSM PBF | Datos geográficos utilizados para preparar la red vial. |
| Valhalla | Cálculo de rutas, distancias y tiempos estimados. |
| Leaflet | Visualización del mapa y los recorridos. |

La disponibilidad de un mapa visible no garantiza que el motor de rutas se encuentre preparado.

## 13. Configuración del catálogo comercial

Una instalación nueva incluye fichas de demostración para comprobar el funcionamiento inicial.

El repositorio también contiene recursos para la incorporación de emprendimientos del territorio.

| Recurso | Contenido |
|---|---|
| `data/catalog.json` | Catálogo inicial de demostración. |
| `data/angostura_entrepreneurs.json` | Manifiesto de emprendimientos de Angostura. |
| `data/angostura_media/` | Recursos fotográficos asociados. |
| `backend/angostura_import.py` | Lógica de importación. |

### Datos del manifiesto de Angostura

| Indicador | Cantidad |
|---|---:|
| Emprendimientos registrados | 62 |
| Ubicaciones marcadas como verificadas | 51 |
| Ubicaciones pendientes de verificación | 11 |

Estas cantidades corresponden al manifiesto incluido en la revisión documentada. El catálogo de una instalación puede variar.

### Importación de información

Para consultar las opciones disponibles en un entorno de desarrollo previamente iniciado:

```bash
./quibar --dev admin import-angostura apply --help
```

La importación requiere que el manifiesto y las imágenes estén disponibles dentro del contenedor y que exista un administrador activo responsable de la operación.

> **Advertencia:** la importación masiva puede eliminar puntos de interés, sustituir comercios y suspender registros existentes. Realizar previamente un respaldo y ensayar el procedimiento en un ambiente aislado.

También es posible gestionar las fichas individualmente desde el panel administrativo.

## 14. Configuración de la ubicación del tótem

El origen de los recorridos se configura desde el panel administrativo.

1. Iniciar sesión con una cuenta de administrador.
2. Seleccionar «Atractivos y tótem».
3. Buscar la sección «Ubicación de este tótem».
4. Registrar el nombre de la estación.
5. Ingresar la latitud y longitud verificadas.
6. Registrar la fuente de verificación.
7. Marcar «Ubicación verificada».
8. Seleccionar «Guardar ubicación».
9. Comprobar el marcador «Usted está aquí» en la interfaz pública.

La ubicación debe corresponder al punto físico donde se encuentra instalado el equipo.

## 15. Configuración de síntesis de voz

El sistema utiliza Piper para generar audio localmente a partir de información textual.

La configuración predeterminada utiliza el siguiente modelo:

```env
QUIBAR_VOICE=es_ES-davefx-medium
```

Consultar los registros del servicio:

```bash
./quibar logs speech
```

Para comprobar el funcionamiento:

1. Seleccionar un destino con ubicación verificada.
2. Calcular un recorrido.
3. Pulsar «Escuchar a Quíbar».
4. Comprobar la reproducción del audio.
5. Pulsar «Detener voz».

La reproducción de voz se realiza cuando el visitante la solicita.

## 16. Entorno de desarrollo

El proyecto permite utilizar un ambiente de desarrollo independiente de producción.

### Iniciar desarrollo

```bash
./quibar desarrollar
```

### Direcciones predeterminadas

| Servicio | Dirección |
|---|---|
| Frontend de desarrollo | http://127.0.0.1:3000 |
| API de desarrollo | http://127.0.0.1:8001 |
| Aplicación de producción | http://127.0.0.1:8000 |

### Consultar registros

```bash
./quibar --dev logs app
```

### Detener desarrollo

```bash
./quibar --dev detener
```

Los ambientes utilizan configuraciones y volúmenes independientes para evitar que las pruebas modifiquen los datos de producción.

## 17. Ejecución de pruebas

Quíbar incorpora pruebas automatizadas para verificar el funcionamiento de sus componentes.

```bash
./quibar --dev probar
```

| Herramienta | Responsabilidad |
|---|---|
| Vitest | Pruebas del frontend. |
| unittest | Pruebas del backend. |
| TypeScript | Verificación de tipos. |
| Vite | Compilación de la interfaz. |

El lanzador ejecuta una selección de pruebas del proyecto. Las pruebas complementarias se encuentran documentadas en la sección [[Pruebas]].

## 18. Respaldos y recuperación

### Crear un respaldo

```bash
./quibar respaldo
```

El respaldo se almacena en el directorio:

```text
backups/
```

Los archivos se generan en formato `.tar.gz`.

Dependiendo de los recursos instalados, el respaldo contiene:

- Base de datos SQLite.
- Fotografías y logotipos.
- Cartografía MBTiles.
- Recursos de enrutamiento.

La configuración privada, los modelos de inteligencia artificial y los recursos de voz deben resguardarse por separado.

Durante la creación del respaldo, el lanzador detiene temporalmente los servicios que podrían modificar la información.

### Comprobar el contenido

```bash
tar -tzf backups/ARCHIVO.tar.gz
```

### Restauración en un ambiente de prueba

```bash
./quibar --dev restaurar /ruta/ARCHIVO.tar.gz
```

> **Advertencia:** la restauración reemplaza información del ambiente de destino. Verificar previamente el archivo, la versión de la aplicación y los volúmenes seleccionados.

Después de restaurar, comprobar el catálogo, las fotografías, los permisos, la cartografía y los recorridos.

## 19. Comandos de administración

| Acción | Comando |
|---|---|
| Iniciar producción | `./quibar iniciar` |
| Detener producción | `./quibar detener` |
| Iniciar desarrollo | `./quibar desarrollar` |
| Detener desarrollo | `./quibar --dev detener` |
| Crear primer administrador | `./quibar admin` |
| Consultar registros generales | `./quibar logs` |
| Consultar backend | `./quibar logs app` |
| Consultar motor de rutas | `./quibar logs routing` |
| Consultar síntesis de voz | `./quibar logs speech` |
| Consultar preparación del modelo | `./quibar logs model-init` |
| Ejecutar pruebas | `./quibar --dev probar` |
| Generar respaldo | `./quibar respaldo` |
| Importar cartografía | `./quibar importar-mapa ARCHIVO` |
| Preparar rutas | `./quibar preparar-rutas ARCHIVO` |

En Windows PowerShell, sustituir `./quibar` por `.\quibar.cmd`.

## 20. Solución de problemas frecuentes

| Problema | Posible causa | Solución |
|---|---|---|
| La aplicación no inicia | Docker detenido | Iniciar Docker y comprobar su estado. |
| Puerto ocupado | Otro servicio utiliza el puerto | Revisar `QUIBAR_PORT`. |
| El mapa no aparece | Cartografía ausente | Comprobar el archivo MBTiles. |
| No se calculan rutas | Red vial sin preparar | Verificar Valhalla y el archivo OSM PBF. |
| El asistente responde en modo básico | Modelo no disponible | Revisar el proveedor configurado y los registros. |
| No se reproduce audio | Servicio Piper no disponible | Revisar `speech` y la salida de audio. |
| Una ficha no aparece | Estado pendiente o suspendido | Revisar su estado y el rubro asociado. |
| No se habilita una ruta | Ubicación sin verificar | Comprobar coordenadas, sector y fuente. |
| No permite ingresar al panel | Credenciales, cuenta o acceso incorrectos | Verificar la cuenta y el entorno autorizado. |

## 21. Lista de verificación de la instalación

Antes de entregar el sistema para su utilización, comprobar los siguientes puntos:

- [ ] Docker se encuentra operativo.
- [ ] La aplicación inicia correctamente.
- [ ] La API responde.
- [ ] Existe una cuenta administrativa autorizada.
- [ ] El catálogo contiene la información esperada.
- [ ] Las fotografías se visualizan correctamente.
- [ ] La ubicación del tótem está verificada.
- [ ] La cartografía local se encuentra disponible.
- [ ] Valhalla calcula rutas peatonales y vehiculares.
- [ ] Las paradas requieren confirmación del visitante.
- [ ] El asistente responde con información del catálogo.
- [ ] El modo básico funciona ante una falla del modelo.
- [ ] Piper reproduce correctamente el audio.
- [ ] Los códigos QR pueden escanearse.
- [ ] Las métricas registran las interacciones.
- [ ] La auditoría registra las acciones administrativas.
- [ ] El reinicio por inactividad funciona.
- [ ] Se ha comprobado el funcionamiento sin internet.
- [ ] Se ha generado y verificado un respaldo.
- [ ] Se ha ensayado la recuperación de los datos.

## 22. Documentación complementaria

- [Repositorio oficial](https://github.com/hcontrerase3-hub/quibar)
- [README del proyecto](https://github.com/hcontrerase3-hub/quibar/blob/main/README.md)
- [Configuración Docker](https://github.com/hcontrerase3-hub/quibar/blob/main/docs/docker.md)
- [Guía de despliegue](https://github.com/hcontrerase3-hub/quibar/blob/main/docs/deployment.md)
- [Configuración de mapas y rutas](https://github.com/hcontrerase3-hub/quibar/blob/main/docs/map-circuit.md)
- [Docker Compose](https://github.com/hcontrerase3-hub/quibar/blob/main/compose.yaml)
- [Variables de entorno](https://github.com/hcontrerase3-hub/quibar/blob/main/docker.env.example)
- [Versión documentada del proyecto](https://github.com/hcontrerase3-hub/quibar/tree/255775e6122aa46035bf79773f90fb2cb63774fd)

---

## Navegación

- [[Home]]
- [[Descripción del proyecto]]
- [[Arquitectura]]
- [[Base de datos]]
- [[Inteligencia artificial]]
- [[Mapas y rutas]]
- [[Seguridad]]
- [[Pruebas]]
- [[Manuales]]
- [[Equipo]]