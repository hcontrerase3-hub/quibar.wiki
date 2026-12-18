El mapa de **Quíbar** permite explorar comercios y atractivos de Santa Bárbara, Huequecura, Ralco y Quilaco. El visitante puede calcular un recorrido desde el tótem, elegir paradas y llevar las indicaciones al celular mediante un código QR.

Con la cartografía y la red vial instaladas, el tótem puede **mostrar el mapa, calcular rutas y generar el QR sin internet**. Al escanearlo, Google Maps vuelve a calcular el recorrido en el teléfono y puede necesitar conexión.

## Cómo planificar un recorrido

1. Abre **Lugares** y busca un destino por nombre, sector o tipo de lugar. También puedes tocar un marcador del mapa.
2. Revisa la ficha y pulsa **Cómo llegar** si la ubicación está verificada.
3. Elige **A pie** o **En vehículo**. Consulta la distancia, el tiempo estimado y las indicaciones paso a paso.
4. Revisa cuánto tiempo agrega cada parada sugerida. Pulsa **Añadir parada** para incorporarla o continúa con la ruta actual.
5. Pulsa **Llevar recorrido al celular** y escanea el código QR con la cámara del teléfono.

**Usted está aquí** indica la posición configurada del tótem. **Centrar mapa** vuelve a esa zona y **Ver circuito** muestra el territorio completo.

## Cómo funciona el mapa sin conexión

Quíbar utiliza dos recursos geográficos independientes. El archivo **MBTiles** contiene las imágenes del mapa a distintos niveles de zoom. El archivo **OSM PBF** aporta los datos de caminos a partir de los que Valhalla construye la red vial. Por eso es posible ver el mapa aunque el motor de rutas todavía esté preparando los caminos.

```mermaid
flowchart LR
    subgraph Datos["Recursos locales"]
        M["MBTiles · imágenes del mapa"]
        C["SQLite · lugares y tótem"]
        P["OSM PBF · caminos"]
    end
    M --> T["API de teselas"]
    C --> L["API de lugares"]
    P --> V["Valhalla · red vial"]
    V --> R["API de rutas"]
    L --> R
    T --> F["Mapa interactivo con Leaflet"]
    L --> F
    R --> F
```

| Componente | Función |
|---|---|
| OpenStreetMap (OSM) | Aporta datos geográficos y viales. El mapa conserva la atribución a sus colaboradores. |
| MBTiles | Almacena las imágenes del mapa en un archivo local. Quíbar admite PNG, JPEG y WebP. |
| Leaflet | Muestra el mapa, los marcadores y el trazado del recorrido en la pantalla táctil. |
| FastAPI | Entrega las imágenes y los lugares públicos, valida las solicitudes y consulta el motor de rutas. |
| Valhalla | Calcula caminos, distancias, tiempos e indicaciones según el modo de transporte. |

## Qué lugares pueden usarse como destino

La publicación de una ficha y la habilitación de una ruta se verifican por separado.

| Elemento | Condiciones |
|---|---|
| Tótem | El origen requiere latitud, longitud y ubicación verificada por el equipo administrador. |
| Comercio | La ficha debe estar aprobada y pertenecer a un rubro activo. Para habilitar el recorrido se requieren coordenadas dentro del circuito, fuente de ubicación y verificación. |
| Atractivo | Debe estar aprobado, tener el acceso verificado y pertenecer a un sector válido, con coordenadas dentro del circuito. |

Un comercio sin ubicación verificada puede aparecer en el catálogo. Quíbar mantiene disponible su información y omite las coordenadas en la respuesta pública. Cuando se solicita un recorrido, el backend vuelve a verificar la disponibilidad de cada lugar.

## Cómo se evalúan las paradas

Valhalla calcula primero el recorrido con el destino y las paradas ya confirmadas. Después, Quíbar prueba dónde incorporar cada candidato y compara los tiempos de viaje.

**Ejemplo.** Si el recorrido actual tarda 18 minutos y la alternativa tarda 20, Quíbar muestra **+2 min**. La estimación excluye el tiempo de visita y el tráfico en tiempo real.

```mermaid
flowchart TD
    A["Calcular el recorrido actual"] --> B{"¿Ya hay tres paradas?"}
    B -->|Sí| C["Mostrar el recorrido"]
    B -->|No| D["Buscar lugares próximos al trazado"]
    D --> E["Calcular el tiempo adicional de cada opción"]
    E --> F{"¿Hay desvíos dentro del límite?"}
    F -->|No| C
    F -->|Sí| G["Mostrar hasta tres sugerencias"]
    G --> H{"¿El visitante confirma una parada?"}
    H -->|No| C
    H -->|Sí| I["Insertar la parada y conservar las anteriores"]
    I --> A
```

### Límites de las sugerencias del mapa

| Modalidad | Distancia máxima al trazado para preseleccionar lugares | Tiempo adicional máximo por parada | Variable de Docker |
|---|---:|---:|---|
| A pie | 600 m | 5 min | `QUIBAR_WALK_DETOUR_MIN` |
| En vehículo | 2.500 m | 15 min | `QUIBAR_DRIVE_DETOUR_MIN` |

La distancia al trazado sirve para seleccionar candidatos. El tiempo adicional se calcula por los caminos disponibles. Por ejemplo, un comercio al otro lado del río puede estar cerca en el mapa y exigir un desvío largo hasta el puente.

El sistema evalúa hasta **12 candidatos** y presenta hasta **3 sugerencias** por consulta. Prioriza categorías que faltan en el recorrido y evita repetir alojamiento o gastronomía cuando ya están incluidos. El recorrido admite hasta **3 paradas confirmadas**, distintas entre sí y del destino.

> **Cuando el visitante pide una alternativa en el chat**, el asistente puede evaluar lugares concretos con un límite de hasta tres veces el valor configurado. Con los ajustes de Docker de esta versión, equivale a 15 minutos a pie o 45 en vehículo. Si no encuentra opciones a pie, también puede evaluar el trayecto en vehículo. Conviene revisar la modalidad y el tiempo adicional antes de confirmar.

## Qué contiene el código QR

El tótem crea un enlace de Google Maps con los datos del recorrido activo.

| Parámetro | Contenido |
|---|---|
| `origin` | Coordenadas del tótem. |
| `destination` | Coordenadas del destino. |
| `travelmode` | Modalidad seleccionada, `walking` o `driving`. |
| `waypoints` | Coordenadas de las paradas confirmadas en orden, si las hay. |

El teléfono recibe los puntos del viaje. Google Maps calcula su propio trazado, por lo que el camino y la duración pueden variar respecto a Valhalla. Las sugerencias pendientes de confirmación quedan fuera del QR.

En las estadísticas, `QR_MOSTRADO` contabiliza las veces que se muestra el código. El tótem desconoce si el visitante lo escaneó.

## Instalación de los recursos geográficos

Con Quíbar instalado y los archivos preparados, ejecuta estos comandos desde la raíz del proyecto. Sustituye las rutas de ejemplo por las de tus archivos. Antes de importar, comprueba que ambos paquetes cubran el circuito y conserva los avisos de atribución y licencia.

```bash
./quibar respaldo
./quibar importar-mapa /ruta/circuito.mbtiles
./quibar preparar-rutas /ruta/region.osm.pbf
./quibar logs routing
```

Espera a que Valhalla termine de construir la red vial. Luego comprueba que el mapa se vea a distintos niveles de zoom y calcula un recorrido en ambas modalidades. Para actualizar paquetes existentes, revisa las instrucciones de reemplazo de la [guía de cartografía](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/docs/map-circuit.md).

## Diagnóstico

| Situación | Qué revisar |
|---|---|
| Se ve la ficha, pero falta el marcador. | Verifica las coordenadas, la fuente y la validación de la ubicación. |
| Se ven los lugares, pero falta el fondo del mapa. | Comprueba el formato, la cobertura y la instalación del archivo MBTiles. |
| El mapa se ve, pero el cálculo falla. | Verifica el origen del tótem, el estado de Valhalla y la existencia de caminos para la modalidad elegida. Si falla un nuevo cálculo, la interfaz conserva la ruta activa anterior. |
| El QR abre un camino diferente. | Compara el origen, las paradas, el destino y la modalidad. Google Maps puede elegir otros caminos para unir los mismos puntos. |

## Código y pruebas

Versión documentada [`255775e`](https://github.com/hcontrerase3-hub/quibar/commit/255775e6122aa46035bf79773f90fb2cb63774fd).

- [Lugares públicos y ubicación del tótem](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/territory.py)
- [Instalación de MBTiles](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/maps.py) y [entrega de teselas](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/public.py)
- [Cálculo de rutas y evaluación de desvíos](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/routes.py)
- [Límites configurados en Docker](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/compose.yaml)
- [Interfaz del recorrido](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/app/page.tsx) y [construcción del enlace para el QR](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/app/map-types.ts)
- [Pruebas de rutas, paradas y manejo de errores](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_routes.py)

---

[[Home]] · [[Descripción del proyecto]] · [[Arquitectura]] · [[Instalación]] · [[Base de datos]] · [[Inteligencia artificial]] · [[Seguridad]] · [[Pruebas]] · [[Manuales]] · [[Equipo]]
