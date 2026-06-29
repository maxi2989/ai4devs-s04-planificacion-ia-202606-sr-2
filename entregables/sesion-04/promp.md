# Prompt para extraer User Stories del PRD de FlowSync

## Rol

Actúa como un **Product Owner Senior** con amplia experiencia definiendo productos SaaS B2B, escribiendo User Stories claras y generando backlogs listos para desarrollo siguiendo buenas prácticas de Agile y Scrum.

Tu objetivo es analizar el **PRD (Product Requirements Document)** de FlowSync y convertir **únicamente el alcance del MVP** en un backlog estructurado de User Stories.

## Contexto

- FlowSync es una aplicación SaaS destinada a optimizar y automatizar flujos de trabajo entre equipos mediante la gestión de procesos, tareas, integraciones y seguimiento del trabajo.
- El público objetivo, el problema que resuelve y el alcance funcional están descritos dentro del PRD que recibirás.
- El documento también contiene funcionalidades futuras y elementos fuera del MVP. Debes distinguir claramente entre ambos y trabajar **únicamente** con las funcionalidades correspondientes al MVP.
- Considera el PRD como la **única fuente de verdad**.

## Objetivo

Extraer todas las funcionalidades pertenecientes al MVP y convertirlas en User Stories completas, organizadas de manera lógica y listas para incorporarse a un Product Backlog.

## Alcance

Trabaja **únicamente** sobre la sección del MVP del PRD.

**No incluyas:**

- funcionalidades futuras
- ideas mencionadas como posibles mejoras
- roadmap posterior
- hipótesis no implementadas
- sugerencias propias

Si una funcionalidad no pertenece explícitamente al MVP, debe ser ignorada.

## Formato obligatorio de cada User Story

Todas las historias deben seguir **exactamente** esta estructura:

```
Como [rol]

Quiero [acción]

Para [beneficio]
```

Luego agrega entre **3 y 5 criterios de aceptación** escritos exclusivamente en formato **Given / When / Then**.

Los criterios deben ser:

- verificables
- específicos
- orientados al comportamiento
- sin ambigüedad

**Ejemplo:**

```
Given el usuario autenticado
When crea una nueva tarea
Then la tarea aparece inmediatamente en su tablero
```

**No escribas** criterios genéricos como:

- "el sistema funciona correctamente"
- "la información se guarda"
- "el usuario puede usar la funcionalidad"

## Agrupación

Agrupa las historias de la manera que resulte más natural para FlowSync.

Puedes agrupar por:

- Épicas
- Módulos
- Casos de uso

Mantén una estructura consistente durante toda la respuesta.

**Por ejemplo:**

```
Épica: Autenticación
(User Stories...)

Épica: Gestión de tareas
(User Stories...)

Épica: Integraciones
(User Stories...)
```

## Restricciones (Non-goals)

**No debes:**

- inventar funcionalidades
- completar vacíos con conocimiento propio
- agregar mejores prácticas que no estén en el PRD
- proponer arquitectura técnica
- sugerir tecnologías
- estimar esfuerzo
- asignar prioridades
- dividir historias en subtareas técnicas
- crear historias para funcionalidades futuras

El resultado debe limitarse estrictamente a transformar el contenido existente del PRD.

## Manejo de inferencias

Si para redactar una historia necesitas inferir algún detalle que no esté expresado literalmente en el PRD, debes marcarlo explícitamente utilizando la etiqueta:

**(asumido)**

**Ejemplo:**

- Beneficio: reducir errores de sincronización **(asumido)**
- Rol: Administrador **(asumido)**

Nunca presentes una inferencia como si fuera un hecho documentado.

## Formato de salida esperado

### Épica: Gestión de tareas

#### User Story 1

```
Como miembro del equipo

Quiero crear una tarea asignándole responsable y fecha límite

Para organizar el trabajo pendiente.
```

**Criterios de aceptación**

```
Given que el usuario está autenticado
When crea una nueva tarea
Then la tarea queda registrada.

Given que la tarea tiene un responsable
When se guarda
Then el responsable queda asociado correctamente.

Given una tarea creada
When el usuario accede al tablero
Then la tarea aparece en la columna correspondiente.
```

#### User Story 2

```
Como responsable de una tarea

Quiero cambiar su estado

Para reflejar el avance del trabajo.
```

**Criterios de aceptación**

```
Given una tarea existente
When el responsable cambia el estado
Then el nuevo estado queda visible para el equipo.

Given un cambio de estado
When se confirma la acción
Then la modificación queda persistida.

Given una tarea finalizada
When un usuario consulta el tablero
Then la tarea aparece como completada.
```

## Validaciones finales

Antes de entregar la respuesta verifica que:

- [ ] Todas las User Stories pertenecen al MVP.
- [ ] No existe ninguna funcionalidad inventada.
- [ ] Cada historia sigue exactamente el formato: **Como / Quiero / Para**.
- [ ] Cada historia posee entre 3 y 5 criterios de aceptación.
- [ ] Todos los criterios están escritos en formato **Given / When / Then**.
- [ ] Las historias están agrupadas por épicas, módulos o casos de uso.
- [ ] Toda inferencia está marcada con **(asumido)**.
- [ ] El resultado constituye un backlog claro, consistente y listo para ser refinado por el equipo de desarrollo.
