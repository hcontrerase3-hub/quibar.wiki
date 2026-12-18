Quíbar permite explorar el catálogo público sin iniciar sesión. Para modificar fichas, administrar cuentas o cambiar el origen de las rutas, el personal debe ingresar al panel `/admin` con su correo institucional y contraseña.

El backend comprueba la sesión y los permisos en cada solicitud protegida. Por ejemplo, si un operador intenta aprobar una ficha directamente desde la API, el servidor rechaza la operación aunque la solicitud incluya todos los datos de la ficha.

## Roles y permisos

| Acción | Operador Territorial | Administrador |
|---|:---:|:---:|
| Crear y editar fichas comerciales y atractivos | Sí | Sí |
| Gestionar fotografías y logotipos | Sí | Sí |
| Aprobar fichas y atractivos | No | Sí |
| Consultar estadísticas de uso del tótem | Sí | Sí |
| Consultar la ubicación del tótem | Sí | Sí |
| Cambiar la ubicación del tótem | No | Sí |
| Consultar el registro de auditoría | No | Sí |
| Crear, editar y desactivar cuentas | No | Sí |

**Ejemplo de moderación.** Si un operador reemplaza el logotipo de un comercio aprobado, la ficha vuelve al estado `Pendiente`. Un administrador debe revisarla y aprobarla para que vuelva a aparecer en el catálogo público.

## Inicio de sesión

```mermaid
flowchart TD
    A["Ingresar correo y contraseña"] --> B{"¿Red y origen permitidos?"}
    B -->|No| C["403 · Acceso denegado"]
    B -->|Sí| D{"¿Quedan intentos disponibles?"}
    D -->|No| E["429 · Esperar antes de reintentar"]
    D -->|Sí| F{"¿Credenciales válidas y cuenta activa?"}
    F -->|No| G["Rechazar el inicio de sesión"]
    F -->|Sí| H["Crear sesión y token CSRF"]
    H --> I["Registrar el acceso en auditoría"]
    I --> J["Abrir el panel según el rol"]
```

### Contraseñas e intentos de acceso

- Al crear una cuenta o establecer una nueva contraseña, Quíbar exige al menos **12 caracteres**.
- El servidor utiliza **Argon2id** para generar y verificar el hash de la contraseña. La tabla `usuario_admin` conserva el resultado en `password_hash`.
- El backend admite **cinco solicitudes de inicio de sesión en una ventana de diez minutos** por dirección de origen observada. El contador incluye los accesos correctos. Al superar el límite, devuelve `429`.

En Docker, Nginx presenta las solicitudes al backend con la dirección local. Por eso, varias personas que accedan mediante ese proxy pueden compartir el mismo límite de intentos.

Referencia técnica de OWASP sobre [almacenamiento de contraseñas](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).

### Duración y cierre de la sesión

La sesión administrativa dura hasta **ocho horas desde el inicio de sesión**. El navegador recibe una cookie llamada `quibar_session` y la base de datos conserva un hash SHA-256 del identificador de sesión.

| Atributo de la cookie | Comportamiento |
|---|---|
| `HttpOnly` | Impide que el JavaScript de la página lea la cookie. |
| `SameSite=Strict` | Restringe el envío de la cookie en solicitudes procedentes de otros sitios. |
| `Secure` | Quíbar activa este atributo cuando recibe la solicitud por HTTPS. |

Al pulsar **Cerrar sesión**, el servidor elimina la sesión y solicita al navegador que borre la cookie. Guardar cambios en una cuenta existente también revoca sus sesiones. Si una cuenta queda desactivada, el backend rechaza sus solicitudes protegidas.

## Protección de las modificaciones

Una falsificación de solicitud entre sitios (CSRF) ocurre cuando otro sitio intenta aprovechar una sesión abierta para ejecutar una acción sin consentimiento del usuario.

Quíbar genera un token CSRF al iniciar sesión. En las operaciones autenticadas que modifican datos, el panel lo envía en la cabecera `X-CSRF-Token`. El servidor lo compara con el valor de la sesión y, si la solicitud incluye la cabecera `Origin`, comprueba que coincida con el origen esperado.

```mermaid
flowchart TD
    A["Solicitud de modificación"] --> B{"¿Red autorizada?"}
    B -->|No| F["403 · Operación denegada"]
    B -->|Sí| C{"¿Sesión vigente y cuenta activa?"}
    C -->|No| G["401 · Iniciar sesión"]
    C -->|Sí| D{"¿Origen y token CSRF válidos?"}
    D -->|No| F
    D -->|Sí| E{"¿El rol permite esta acción?"}
    E -->|No| F
    E -->|Sí| H["Validar los datos y ejecutar la operación"]
```

El inicio de sesión tiene un tratamiento propio. Antes de crear la sesión se comprueban la red, el origen cuando está presente, el límite de intentos y las credenciales.

Referencia técnica de OWASP sobre [prevención de CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).

## Acceso local y remoto

La configuración de producción de Docker publica el servicio en `127.0.0.1:8000` de forma predeterminada. Nginx recibe las solicitudes y se comunica con FastAPI mediante el socket privado `/run/quibar/app.sock`.

Para administrar el equipo a distancia, la guía del proyecto contempla **Tailscale Serve** y las reglas de acceso de la red privada. Nginx sustituye la dirección reenviada por `127.0.0.1`. La restricción depende de mantener el puerto publicado únicamente en la interfaz local y de controlar quién puede acceder mediante Tailscale.

> **Antes de habilitar el acceso remoto**, revisa la [guía de instalación en Docker](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/docs/docker.md). Mantén el puerto del proxy fuera de la red pública.

## Fotografías y logotipos

El backend admite archivos JPEG, PNG y WebP de hasta **8 MiB y 20 megapíxeles**. Abre y valida la imagen, ajusta sus dimensiones y la guarda en formato WebP con un nombre generado por el sistema.

En cada solicitud pública de una fotografía o logotipo, el servidor comprueba que la ficha siga aprobada y su rubro esté activo. Si cualquiera de estas condiciones deja de cumplirse, se deniega el acceso incluso mediante un enlace guardado. Las respuestas de imágenes incluyen `Cache-Control: no-store`.

## Auditoría y privacidad

| Registro | Qué conserva | Para qué se utiliza |
|---|---|---|
| Auditoría administrativa | Cuenta responsable, operación, fecha y hora, IP observada y detalles del cambio. | Revisar accesos y reconstruir modificaciones. |
| Métricas del tótem | Tipo de evento, duración cuando corresponde, resultado e identificador de sesión transformado mediante hash cuando está disponible. | Evaluar el uso y el rendimiento del sistema. |

La auditoría registra acciones como iniciar o cerrar sesión, editar una ficha y guardar cambios en una cuenta. Dos disparadores de SQLite bloquean las operaciones de actualización y eliminación de filas en `registro_auditoria`. En el despliegue Docker, la IP registrada corresponde al proxy local. La cuenta utilizada permite atribuir la acción, por lo que conviene asignar una cuenta individual a cada integrante.

La analítica del chat registra la longitud de la consulta y datos operativos sin guardar el texto completo de la pregunta en la métrica. El evento `QR_MOSTRADO` indica que el código apareció en la pantalla. Quíbar desconoce si el visitante lo escaneó.

**Procesamiento de consultas.** Con Ollama instalado en el tótem, la generación puede realizarse localmente. Al configurar OpenRouter, la consulta, parte del diálogo reciente y el contexto seleccionado se envían al proveedor externo. Consulta [[Inteligencia artificial]] para revisar las opciones de despliegue.

## Qué hacer si el panel rechaza una solicitud

| Código | Posible causa | Acción recomendada |
|---|---|---|
| `401` | La sesión venció, se revocó o la cuenta está inactiva. | Vuelve a iniciar sesión. Si el problema continúa, pide que revisen el estado de tu cuenta. |
| `403` | Red u origen no permitidos, token CSRF incorrecto o permisos insuficientes. | Abre el panel desde el acceso autorizado, actualiza la sesión y comprueba si tu rol permite la acción. |
| `429` | Se alcanzó el límite de intentos de acceso. | Espera diez minutos antes de reintentar. Considera los accesos de otras cuentas que utilicen el mismo proxy. |

## Código y pruebas

Versión documentada [`255775e`](https://github.com/hcontrerase3-hub/quibar/commit/255775e6122aa46035bf79773f90fb2cb63774fd).

- [Contraseñas, red, sesiones y protección CSRF](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/security.py)
- [Autenticación, moderación, imágenes y gestión de cuentas](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/admin.py)
- [Permisos sobre atractivos y ubicación del tótem](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/territory.py)
- [Acceso público a fotografías y logotipos](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/public.py)
- [Registro de métricas](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/analytics.py) y [procesamiento de consultas](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/app.py)
- [Disparadores de auditoría](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/migrations/versions/0001_stack.py)
- [Configuración de Docker](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/compose.yaml) y [proxy Nginx](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/ops/docker/nginx.conf)
- [Pruebas de autenticación, permisos, revocación y archivos](https://github.com/hcontrerase3-hub/quibar/blob/255775e6122aa46035bf79773f90fb2cb63774fd/backend/test_stack.py)

---

[[Home]] · [[Descripción del proyecto]] · [[Arquitectura]] · [[Instalación]] · [[Base de datos]] · [[Inteligencia artificial]] · [[Mapas y rutas]] · [[Pruebas]] · [[Manuales]] · [[Equipo]]
