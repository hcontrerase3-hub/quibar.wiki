# Descripción del proyecto

## 1. Introducción

Quíbar es un sistema de información interactivo de autoservicio desarrollado como Proyecto de Título de la carrera de Ingeniería en Informática de INACAP, sede Los Ángeles.

Su propósito es fortalecer la visibilidad de los emprendimientos locales y facilitar el acceso a información comercial y turística del Circuito Angostura, en la Región del Biobío, Chile.

La solución consiste en un tótem interactivo que integra un catálogo digital, cartografía local, inteligencia artificial y planificación de recorridos.

## 2. Problemática

Durante el levantamiento de información, mediante entrevistas y observación en terreno, se identificaron las siguientes dificultades:

- Baja visibilidad de los emprendimientos locales.
- Información comercial dispersa y desactualizada.
- Dependencia de medios físicos de difusión.
- Dificultades de orientación para los visitantes.
- Conectividad limitada en determinados sectores.
- Ausencia de mecanismos centralizados para actualizar la información.

Estas condiciones dificultan que los visitantes conozcan la oferta comercial y turística disponible en el territorio.

## 3. Objetivo general

Desarrollar un sistema interactivo de autoservicio que facilite el acceso a información comercial y turística, contribuya a la visibilidad de los emprendimientos locales y permita orientar a los visitantes del Circuito Angostura.

## 4. Objetivos específicos

- Centralizar la información de emprendimientos y atractivos turísticos en un catálogo digital.
- Implementar un mapa interactivo con información georreferenciada.
- Incorporar un asistente conversacional con inteligencia artificial.
- Permitir el cálculo de rutas peatonales y vehiculares.
- Facilitar la transferencia de recorridos mediante códigos QR.
- Implementar un panel administrativo para gestionar y validar contenidos.
- Registrar métricas de uso para evaluar el funcionamiento del sistema.

## 5. Alcance territorial

El sistema contempla información de los siguientes sectores:

| Sector | Región |
|---|---|
| Santa Bárbara | Biobío |
| Huequecura | Biobío |
| Quilaco | Biobío |
| Ralco | Biobío |

## 6. Usuarios del sistema

| Usuario | Funciones |
|---|---|
| Visitante | Consultar comercios, explorar el mapa, interactuar con el asistente y planificar recorridos. |
| Operador territorial | Registrar, actualizar y gestionar información comercial y turística. |
| Administrador | Aprobar publicaciones, gestionar usuarios, consultar auditorías y configurar el tótem. |

## 7. Funcionamiento general

```mermaid
flowchart TD
    A[Visitante] --> B[Tótem interactivo]
    B --> C[Mapa y catálogo]
    B --> D[Asistente IA]
    C --> E[Consulta de información]
    D --> E
    E --> F[Selección de destino]
    F --> G[Cálculo de ruta]
    G --> H[Recomendación de paradas]
    H --> I{¿Acepta la parada?}
    I -->|Sí| J[Recalcular recorrido]
    J --> H
    I -->|No| K[Recorrido final]
    K --> L[Generación de código QR]
    L --> M[Continuar en el celular]
```

## 8. Funcionalidades principales

### Catálogo digital

Permite consultar emprendimientos mediante fichas que contienen información comercial, servicios, fotografías, horarios y datos de contacto.

### Mapa interactivo

Permite visualizar comercios y atractivos turísticos, realizar búsquedas y filtrar resultados por sector.

### Asistente conversacional

Permite realizar consultas en lenguaje natural utilizando información recuperada desde el catálogo aprobado mediante una estrategia RAG.

### Planificación de recorridos

Permite calcular rutas a pie o en vehículo y evaluar paradas intermedias considerando el tiempo adicional de desplazamiento.

### Códigos QR

Permite trasladar el recorrido al dispositivo móvil del visitante y acceder a los canales de contacto disponibles.

### Administración

Permite gestionar fichas comerciales, atractivos turísticos, usuarios, permisos, métricas y registros de auditoría.

## 9. Funcionamiento sin conexión

Quíbar utiliza una arquitectura Local First que permite mantener las funcionalidades principales mediante recursos instalados localmente.

| Funcionalidad | Disponibilidad sin internet |
|---|---|
| Catálogo comercial local | Sí |
| Mapa con cartografía local | Sí |
| Cálculo de rutas con Valhalla | Sí |
| Generación de códigos QR | Sí |
| Inteligencia artificial con Ollama local | Sí |
| Síntesis de voz con Piper local | Sí |
| Administración local | Sí |
| Información meteorológica actualizada | No |
| Inteligencia artificial mediante OpenRouter | No |
| Navegación externa mediante Google Maps | Depende del dispositivo y su conectividad |

El funcionamiento sin conexión requiere que los recursos y servicios locales se encuentren previamente instalados y configurados.

## 10. Metodología de desarrollo

El proyecto fue desarrollado utilizando Extreme Programming (XP), metodología ágil orientada al desarrollo incremental y la calidad del software.

Entre las prácticas aplicadas se encuentran:

- Iteraciones cortas.
- Retroalimentación continua.
- Desarrollo incremental.
- Refactorización de código.
- Pruebas automatizadas.
- Control de versiones mediante Git y GitHub.
- Comunicación directa entre los integrantes del equipo.

## 11. Valor agregado

Quíbar integra información territorial previamente revisada con herramientas de orientación y recomendaciones contextualizadas.

Su principal aporte consiste en facilitar el descubrimiento de emprendimientos locales durante la planificación de un recorrido, permitiendo que el visitante conozca alternativas cercanas y decida incorporarlas a su itinerario.

## 12. Limitaciones

- La calidad de las recomendaciones depende de la información disponible en el catálogo.
- El cálculo de rutas requiere coordenadas verificadas y cobertura de la red vial.
- Los tiempos de viaje son estimaciones sin información de tráfico en tiempo real.
- El rendimiento de la inteligencia artificial local depende del hardware disponible.
- La actualización de los contenidos requiere intervención de personal autorizado.
- El sistema no gestiona pagos ni reservas comerciales.

---

## Navegación

- [Volver al inicio](https://github.com/hcontrerase3-hub/quibar/wiki)
- [[Arquitectura]]
- [[Instalación]]
- [[Base de datos]]
- [[Inteligencia artificial]]
- [[Mapas y rutas]]
- [[Seguridad]]
- [[Pruebas]]
- [[Manuales]]