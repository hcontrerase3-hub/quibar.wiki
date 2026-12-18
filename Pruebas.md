Las pruebas de Quíbar comprueban el recorrido del visitante, la administración del catálogo y el funcionamiento de los servicios locales. Una regla central se verifica tanto en la interfaz como en el backend. Una parada sugerida solo se incorpora al recorrido cuando el visitante la confirma.

## Qué ejecuta cada comando

Desde la raíz del repositorio, con Docker y Docker Compose disponibles, ejecuta la comprobación habitual.

```bash
./quibar probar
```

En Windows, utiliza `quibar.cmd probar`. El lanzador ejecuta primero seis módulos de Python con una base SQLite temporal y después las pruebas de la interfaz con Vitest. Si la primera etapa falla, comprueba en el registro si la segunda llegó a ejecutarse.

| Grupo | Herramienta | Casos definidos | Incluido en `./quibar probar` |
|---|---|---:|:---:|
| Interfaz del tótem y panel administrativo | Vitest | 41 | Sí |
| Backend principal | unittest | 55 | Sí |
| Chat interactivo, analítica e importación de Angostura | unittest | 17 | No |
| Lanzador de Docker | unittest | 4 | No |
| Cartografía y relieve | unittest | 11 | No |

El inventario corresponde a la [revisión `255775e`](https://github.com/hcontrerase3-hub/quibar/commit/255775e6122aa46035bf79773f90fb2cb63774fd). Se contaron los métodos de prueba de Python y los casos de Vitest, incluidas las variantes parametrizadas. **Estas cifras describen el código.** Para conocer los resultados de una ejecución se necesita su registro. El porcentaje de cobertura requiere una medición independiente.

## Casos de aceptación

| Escenario | Acción | Resultado esperado |
|---|---|---|
| Ficha sin ubicación verificada | Abrir un comercio aprobado que carezca de coordenadas verificadas. | La ficha se puede leer y la opción de calcular una ruta queda deshabilitada u oculta. |
| Parada sugerida | Calcular una ruta y esperar una recomendación. | El itinerario conserva el destino y las paradas anteriores hasta que el visitante confirma la nueva parada. |
| Camino inaccesible | Intentar añadir una parada para la que el motor no encuentra camino. | La interfaz informa del problema y conserva la ruta activa anterior. |
| Código QR | Confirmar una parada, cambiar de modalidad y generar el QR. | El enlace conserva origen, destino, modalidad y paradas confirmadas en orden. |
| Respuesta del asistente | Simular una respuesta con cifras que las fichas no respaldan. | El validador descarta la respuesta y el sistema recurre a la búsqueda local. |
| Permisos administrativos | Intentar aprobar una ficha con el rol Operador Territorial. | El servidor rechaza la aprobación y la ficha permanece sin publicar. |
| Inactividad | Aplicar filtros y dejar el tótem sin interacción durante 60 segundos. | Se limpia la búsqueda, se restablecen los filtros y vuelve la pantalla de bienvenida. |

## Interfaz con Vitest

Las pruebas simulan acciones del visitante y del equipo administrativo. Para ejecutar solo esta parte en un entorno local con Node.js 22.13 o superior, instala las dependencias del proyecto y ejecuta los siguientes comandos.

```bash
npm ci
npm test
npm run build
```

`npm test` ejecuta Vitest. Por separado, `npm run build` comprueba los tipos de TypeScript y genera la compilación de producción con Vite.

| Archivo | Casos | Qué comprueba |
|---|---:|---|
| [`flows.test.tsx`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/app/flows.test.tsx) | 23 | Catálogo, asistente, recorridos, QR, administración y reinicio por inactividad. |
| [`admin-location-picker.test.tsx`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/app/admin-location-picker.test.tsx) | 8 | Selección de coordenadas, arrastre y entrada manual sin mapa. |
| [`territory-map.test.tsx`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/app/territory-map.test.tsx) | 6 | Encuadre del mapa, selección de lugares y controles de navegación. |
| [`weather-card.test.tsx`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/app/weather-card.test.tsx) | 3 | Visualización del clima y comportamiento ante fallos de conexión. |
| [`touch-keyboard.test.tsx`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/app/touch-keyboard.test.tsx) | 1 | Escritura en español, tildes, mayúsculas y números. |

## Backend con unittest

Las pruebas utilizan bases temporales y respuestas simuladas cuando necesitan reproducir condiciones como una caída del modelo o un camino inaccesible. Las pruebas de aceptación con servicios reales se describen más adelante.

### Módulos incluidos en el lanzador

| Archivo | Métodos | Qué comprueba |
|---|---:|---|
| [`test_container.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_container.py) | 8 | Importación, respaldos y protección de datos existentes. |
| [`test_demo_points.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_demo_points.py) | 4 | Carga repetida de datos de demostración y reversión ante errores. |
| [`test_quibar.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_quibar.py) | 11 | Consultas al catálogo y respuestas cuando el modelo no está disponible. |
| [`test_routes.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_routes.py) | 13 | Desvíos, confirmación de paradas, perfiles de transporte y narración. |
| [`test_stack.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_stack.py) | 11 | Autenticación, permisos, CSRF, auditoría y acceso a imágenes. |
| [`test_territory.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_territory.py) | 8 | Ubicación del tótem, verificación de coordenadas y moderación de atractivos. |

### Módulos complementarios

| Archivo | Métodos | Qué comprueba |
|---|---:|---|
| [`test_analytics.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_analytics.py) | 3 | Hash de sesión, agrupación de eventos y exclusión del texto de las consultas. |
| [`test_angostura_import.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_angostura_import.py) | 1 | Importación del catálogo, fotografías y fichas sin ubicación. |
| [`test_interactive_chat.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_interactive_chat.py) | 13 | Conversación, cambios de preferencia y rechazo de cifras sin respaldo. |

Para ejecutar estos tres módulos después de `./quibar probar`, utiliza un entorno virtual de Python 3.12 con las dependencias de `backend/requirements.lock`. En macOS o Linux puedes prepararlo desde la raíz del proyecto.

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements.lock
.venv/bin/python -m unittest backend.test_analytics backend.test_angostura_import backend.test_interactive_chat -v
```

Para ejecutar los nueve módulos del backend en ese entorno, utiliza el descubrimiento de pruebas desde la raíz.

```bash
.venv/bin/python -m unittest discover -s backend -t . -p 'test_*.py' -v
```

## Infraestructura y cartografía

| Archivo | Métodos | Qué comprueba |
|---|---:|---|
| [`test_launcher.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/ops/docker/test_launcher.py) | 4 | Separación de entornos, bloqueo de operaciones y conservación de volúmenes. |
| [`test_atlas.py`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/ops/maps/test_atlas.py) | 11 | Geometría, cobertura del relieve y validación de datos cartográficos. |

Ejecuta las pruebas del lanzador en el entorno de Python. Las pruebas cartográficas utilizan una imagen propia con Mapnik y GDAL.

```bash
.venv/bin/python -m unittest discover -s ops/docker -p 'test_*.py' -v
docker build -t quibar-cartography:local -f ops/maps/Dockerfile ops/maps
docker run --rm -v "$PWD/ops/maps:/scripts:ro" quibar-cartography:local python3 /scripts/test_atlas.py -v
```

## Aceptación con servicios reales

Los dos scripts crean proyectos temporales de Docker Compose y eliminan sus propios recursos al finalizar. Ejecútalos por separado desde la raíz del repositorio.

| Comando | Qué verifica |
|---|---|
| [`ops/docker/acceptance.sh`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/ops/docker/acceptance.sh) | Arranque de la aplicación, acceso HTTP, persistencia al recrear contenedores y recarga en desarrollo. |
| [`ops/routing/acceptance.sh`](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/ops/routing/acceptance.sh) | Construcción de una red vial sintética, cálculo con Valhalla, sugerencias, voz con Piper y generación de un respaldo. |

La red sintética permite repetir el mismo escenario. Para validar la cobertura del circuito turístico, también hay que probar rutas conocidas con los datos geográficos instalados en el tótem.

## GitHub Actions

El flujo [Comprobar Quibar](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/.github/workflows/ci.yml) se inicia manualmente mediante `workflow_dispatch`. En GitHub, abre **Actions**, selecciona **Comprobar Quibar**, elige **Run workflow** y selecciona la rama que deseas verificar.

El flujo ejecuta Vitest, la compilación, una selección de módulos de Python, comprobaciones del lanzador y los scripts de aceptación. Para evaluar una entrega, revisa el commit y los pasos que realmente se ejecutaron. Los módulos complementarios y las pruebas de relieve requieren una ejecución adicional en esta revisión.

## Verificación en el tótem

Antes de una demostración o instalación, registra el resultado de cada comprobación en el equipo de destino.

- [ ] Escribir una consulta con tildes y ñ usando la pantalla táctil.
- [ ] Desconectar internet con los recursos locales preparados y consultar el catálogo, el mapa y una ruta conocida.
- [ ] Comprobar el modo de respuesta del asistente y medir la latencia de Qwen en el equipo.
- [ ] Confirmar una parada y comprobar el cambio de distancia y duración.
- [ ] Escanear el QR con un teléfono y revisar el destino, la modalidad y las paradas. Google Maps puede necesitar conexión y recalcular el trayecto.
- [ ] Pulsar **Escuchar a Quíbar** y comprobar el sonido en los altavoces.
- [ ] Reiniciar el equipo y verificar que el tótem vuelva a quedar disponible.

## Registro de resultados

Para que otra persona pueda reproducir la prueba, guarda la revisión del código, el entorno, el comando y la evidencia. Marca como pendientes los grupos que no se hayan ejecutado.

| Fecha y commit | Equipo o entorno | Comando o escenario | Aprobadas / fallidas / omitidas | Evidencia o incidencia |
|---|---|---|---|---|
| Por completar | — | — | Pendiente | — |

En Vitest revisa por separado los archivos y los casos. En unittest consulta el total de `Ran ... tests`, el estado final y las omisiones. Si hubo un fallo, registra el nombre del caso y el mensaje de error sin incluir contraseñas, tokens ni datos personales.

---

[[Home]] · [[Descripción del proyecto]] · [[Arquitectura]] · [[Instalación]] · [[Base de datos]] · [[Inteligencia artificial]] · [[Mapas y rutas]] · [[Seguridad]] · [[Manuales]] · [[Equipo]]
