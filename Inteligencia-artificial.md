El asistente de **Quíbar** ayuda al visitante a encontrar comercios y atractivos del circuito, consultar sus fichas y elegir paradas para el recorrido. El visitante puede preguntar en lenguaje natural y continuar la conversación sin repetir el destino.

Por ejemplo, después de preguntar «¿Dónde puedo acampar en Quilaco?», puede pedir «¿Y dónde puedo comer de camino?». Quíbar conserva el destino activo, busca una opción y muestra el desvío estimado cuando puede calcularlo. **La parada se incorpora solo cuando el visitante la confirma.**

## Cómo se genera una recomendación

Quíbar utiliza **generación aumentada por recuperación** (RAG, por sus siglas en inglés). Antes de pedir una respuesta al modelo, el sistema consulta el catálogo y selecciona información relevante. Así, el equipo territorial puede actualizar una ficha y aprobarla sin volver a entrenar el modelo.

```mermaid
flowchart TD
    A["Consulta del visitante"] --> B["Consultar el catálogo público"]
    B --> C["Seleccionar fichas y contexto del recorrido"]
    C --> D["Solicitar una respuesta al modelo"]
    D --> E{"¿La respuesta llega y supera la validación?"}
    E -->|Sí| F["Usar la respuesta validada"]
    E -->|No| G["Buscar mediante reglas locales"]
    G --> H{"¿Hay coincidencias?"}
    H -->|No| I["Informar que faltan datos y pedir más detalles"]
    H -->|Sí| J["Preparar una respuesta con las fichas"]
    J --> K["Mostrar la respuesta y las acciones disponibles"]
    F --> K
```

### 1. Recuperar información

La interfaz envía la consulta a `POST /api/quibar/chat`. Cuando el campo `scope` vale `circuit`, el backend consulta los lugares públicos y considera el origen del tótem, el destino activo y el modo de transporte.

- **SQLite FTS5** busca palabras en las fichas comerciales y aporta una puntuación de relevancia mediante BM25.
- **Las reglas de búsqueda** interpretan expresiones relacionadas con necesidades, categorías y sectores. También permiten entender una petición posterior como «el más cercano».
- **El contexto del modelo** incluye hasta 15 lugares aprobados y hasta seis intervenciones recientes del diálogo. Al seleccionar las fichas, el sistema tiene en cuenta el destino activo y la cercanía.

La búsqueda puede ampliarse a otros sectores cuando no encuentra coincidencias en el solicitado. Si el visitante busca un lugar por su nombre, el sistema evita ampliar automáticamente la búsqueda territorial.

### 2. Generar y validar la respuesta

El modelo devuelve un objeto JSON con el texto, la acción propuesta y, cuando corresponde, el identificador del destino o de la parada.

| Acción | Qué hace Quíbar |
|---|---|
| `chat` | Responde a una intervención conversacional, como un saludo. |
| `recommend_destination` | Recomienda un destino y puede ofrecer alternativas. |
| `answer_detail` | Responde sobre una ficha concreta. |
| `refine_stop` | Propone una parada según la nueva preferencia y el destino activo. |

Antes de mostrar la respuesta, el backend comprueba que los identificadores correspondan a lugares públicos. También revisa que el texto mencione la ficha elegida, que las cifras tengan respaldo en los datos permitidos y que los lugares de demostración se identifiquen como tales. Rechaza textos vacíos, de más de 320 caracteres o con patrones de enlaces y datos de contacto.

Estos controles reducen el riesgo de que el modelo invente información. La precisión de las recomendaciones también depende de que el equipo territorial mantenga actualizadas las fichas.

### 3. Evaluar una parada

El modelo interpreta la preferencia del visitante. El motor de rutas **Valhalla** calcula los tiempos de viaje cuando dispone de ubicaciones válidas y de un camino transitable.

```mermaid
flowchart TD
    A["Destino activo"] --> B["Buscar una parada compatible"]
    B --> C{"¿Hay una opción con desvío admisible?"}
    C -->|No| D["Conservar el recorrido actual"]
    C -->|Sí| E["Mostrar la parada y el tiempo adicional"]
    E --> F{"¿Qué elige el visitante?"}
    F -->|Añadir| G["Actualizar el recorrido con la parada"]
    F -->|Otra opción| B
    F -->|Seguir directo| D
```

El tiempo adicional se obtiene al restar la duración del recorrido original a la duración del recorrido con parada. Por ejemplo, si el viaje directo tarda 18 minutos y el trayecto con parada tarda 20, el tótem muestra **+2 minutos**. Esta estimación corresponde al traslado y excluye el tiempo que el visitante permanezca en el lugar.

## Funcionamiento sin internet

La configuración predeterminada utiliza **Qwen 3** mediante **Ollama**. Una vez descargado el modelo e instalados los recursos locales, el asistente puede generar respuestas sin conexión a internet en el propio equipo.

| Configuración | Comportamiento |
|---|---|
| `QUIBAR_MODEL` | Selecciona el modelo de Ollama. El valor predeterminado en Docker es `qwen3:14b-q4_K_M`. |
| `QUIBAR_OLLAMA_MODE` | Permite ejecutar Ollama en Docker (`docker`), en el equipo anfitrión (`native`) o en otro equipo (`remote`). El modo remoto requiere conexión con ese equipo. |
| `QUIBAR_MODEL_TIMEOUT` | Configura el tiempo de espera del cliente HTTP para el modelo. El valor predeterminado es de 6 segundos. |
| `OPENROUTER_API_KEY` | Si se configura una clave, el backend da prioridad a OpenRouter para generar respuestas. |

> **Privacidad y conectividad.** Para mantener la generación en el tótem, deja `OPENROUTER_API_KEY` vacía y utiliza Ollama en modo `docker` o `native`. Al habilitar OpenRouter, la consulta, el diálogo reciente y el contexto seleccionado se envían al proveedor externo y se necesita conexión a internet.

## Respuesta de respaldo

Si el modelo tarda demasiado, falla la conexión o la respuesta no supera la validación, el backend activa el mecanismo de respaldo (*fallback*). Utiliza reglas locales para interpretar la consulta y redacta una respuesta a partir de las fichas disponibles.

Por ejemplo, ante «¿Dónde puedo acampar?», el sistema puede ofrecer alojamientos que coincidan con la búsqueda aunque Ollama esté detenido. Si faltan datos, informa al visitante y puede solicitar una consulta más precisa. El catálogo, el mapa y el cálculo de rutas funcionan de manera independiente del modelo.

## Pruebas del asistente

La suite de pruebas conversacionales incluye casos para comprobar que Quíbar pueda mantener el destino al cambiar una preferencia, descartar cifras sin respaldo, ofrecer otra parada al rechazar una sugerencia y responder cuando falla el proveedor.

Para ejecutar las pruebas del proyecto en contenedores desde la raíz del repositorio, utiliza el siguiente comando.

```bash
./quibar probar
```

## Código de referencia

Versión documentada [`255775e`](https://github.com/hcontrerase3-hub/quibar/commit/255775e6122aa46035bf79773f90fb2cb63774fd).

- [Recuperación de fichas y construcción del contexto](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/rag.py)
- [Validación de respuestas](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/app.py#L371-L400)
- [Conversación del circuito y respuesta de respaldo](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/app.py#L805-L1064)
- [Planificación de rutas y paradas](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/routes.py)
- [Configuración de Docker](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/compose.yaml)
- [Pruebas del asistente](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_interactive_chat.py)

---

[[Home]] · [[Descripción del proyecto]] · [[Arquitectura]] · [[Instalación]] · [[Base de datos]] · [[Mapas y rutas]] · [[Seguridad]] · [[Pruebas]] · [[Manuales]] · [[Equipo]]
