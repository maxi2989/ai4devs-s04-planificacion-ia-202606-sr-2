### Épica: Autenticación y gestión de cuenta

#### User Story 1

```
Como visitante

Quiero crear una cuenta con email y contraseña

Para acceder a FlowSync y gestionar mis tareas personales.
```

**Criterios de aceptación**

```
Given que soy un visitante no registrado
When intento crear una cuenta con un email no registrado y una contraseña de al menos 8 caracteres
Then la cuenta queda creada y puedo acceder a FlowSync.

Given que intento registrarme con un email ya registrado
When envío el formulario de registro
Then el sistema indica que el email ya está registrado y me ofrece ir al inicio de sesión.

Given que intento registrarme con una contraseña de menos de 8 caracteres
When envío el formulario de registro
Then el sistema muestra un error de validación comprensible.

Given un registro exitoso
When accedo por primera vez a FlowSync
Then veo una pantalla de bienvenida que explica en una frase qué hace FlowSync y me invita a crear mi primera tarea.
```

#### User Story 2

```
Como usuario registrado

Quiero iniciar sesión con mi email y contraseña

Para acceder a mis tareas personales.
```

**Criterios de aceptación**

```
Given que tengo una cuenta registrada
When inicio sesión con email y contraseña correctos
Then accedo a FlowSync con una sesión activa mantenida mediante tokens de acceso.

Given que introduzco credenciales incorrectas
When intento iniciar sesión
Then el sistema no me concede acceso y muestra un error comprensible.

Given que estoy autenticado
When navego por la aplicación
Then solo veo mis propios datos y no los de otros usuarios.
```

#### User Story 3

```
Como usuario autenticado

Quiero cerrar sesión

Para proteger mi cuenta cuando termino de usar FlowSync.
```

**Criterios de aceptación**

```
Given que tengo una sesión activa
When cierro sesión
Then quedo desautenticado y no puedo acceder a mis tareas sin volver a iniciar sesión.

Given que he cerrado sesión
When intento acceder a funcionalidades que requieren autenticación
Then el sistema me solicita iniciar sesión nuevamente.

Given que cierro sesión
When otro usuario accede al mismo navegador **(asumido)**
Then no puede ver mis datos sin autenticarse con sus propias credenciales.
```

---

### Épica: Gestión de tareas

#### User Story 4

```
Como usuario autenticado

Quiero crear una tarea indicando al menos un título

Para registrar un pendiente con la información que necesite.
```

**Criterios de aceptación**

```
Given que estoy autenticado
When creo una tarea con un título
Then la tarea queda registrada en mi cuenta.

Given que creo una tarea sin indicar descripción ni fecha límite
When guardo la tarea
Then la tarea queda creada con esos campos vacíos.

Given que creo una tarea con descripción y/o fecha límite opcionales
When guardo la tarea
Then la tarea queda registrada con la información proporcionada.

Given una tarea recién creada
When consulto su estado
Then aparece como pending (pendiente).
```

#### User Story 5

```
Como usuario autenticado

Quiero ver el listado de mis tareas

Para conocer qué pendientes tengo activos.
```

**Criterios de aceptación**

```
Given que tengo tareas registradas
When accedo al listado de tareas
Then veo todas mis tareas.

Given que tengo tareas registradas
When accedo al listado por defecto
Then las tareas más relevantes para "hoy" aparecen primero.

Given que no tengo ninguna tarea (cuenta nueva o todas archivadas)
When accedo al listado
Then veo un estado vacío con una invitación a crear la primera tarea.

Given que estoy autenticado
When consulto mi listado de tareas
Then no veo tareas de otros usuarios.
```

#### User Story 6

```
Como usuario autenticado

Quiero editar cualquier campo de una tarea existente

Para mantener actualizada la información de mis pendientes.
```

**Criterios de aceptación**

```
Given una tarea existente mía
When modifico su título, descripción, estado o fecha límite
Then los cambios quedan guardados en la tarea.

Given una tarea existente
When edito uno o varios de sus campos
Then los demás campos conservan su valor anterior salvo que yo los modifique.

Given que intento editar una tarea que no me pertenece **(asumido)**
When confirmo la edición
Then el sistema no permite la modificación.
```

#### User Story 7

```
Como usuario autenticado

Quiero borrar una tarea

Para eliminar pendientes que ya no necesito.
```

**Criterios de aceptación**

```
Given una tarea existente mía
When la borro
Then la tarea deja de aparecer en mi listado.

Given una tarea borrada
When consulto mi listado de tareas
Then la tarea eliminada no está disponible.

Given que borro una tarea con fecha límite conectada a Google Calendar
When la eliminación se confirma
Then el evento correspondiente en Google Calendar se elimina o se marca según corresponda.
```

#### User Story 8

```
Como usuario autenticado

Quiero cambiar el estado de una tarea

Para reflejar si está pendiente, completada o archivada.
```

**Criterios de aceptación**

```
Given una tarea en estado pending
When la marco como completed
Then su estado cambia a completed.

Given una tarea existente
When cambio su estado a archived
Then la tarea queda archivada.

Given una tarea completada con fecha límite sincronizada con Google Calendar
When marco la tarea como completed
Then el evento correspondiente en Google Calendar se elimina o se marca según corresponda.

Given un cambio de estado confirmado
When consulto la tarea
Then el nuevo estado queda visible en mi listado.
```

---

### Épica: Organización y filtrado

#### User Story 9

```
Como usuario autenticado

Quiero filtrar mis tareas por estado

Para ver solo las pendientes, completadas, archivadas u otro estado concreto.
```

**Criterios de aceptación**

```
Given que tengo tareas en distintos estados
When filtro por pending
Then solo veo las tareas pendientes.

Given que tengo tareas en distintos estados
When filtro por completed
Then solo veo las tareas completadas.

Given que tengo tareas en distintos estados
When filtro por archived
Then solo veo las tareas archivadas.

Given un filtro activo
When lo quito o cambio de filtro
Then el listado se actualiza según el criterio seleccionado.
```

---

### Épica: Exportación

#### User Story 10

```
Como usuario autenticado

Quiero exportar mis tareas a un archivo CSV

Para llevarme mis datos fuera de FlowSync.
```

**Criterios de aceptación**

```
Given que tengo tareas registradas
When exporto mis tareas a CSV
Then obtengo un archivo descargable.

Given un archivo CSV exportado
When lo abro
Then incluye, como mínimo, el título, la descripción, el estado y la fecha límite de cada tarea.

Given que exporto mis tareas
When genero el archivo
Then solo se incluyen mis tareas y no las de otros usuarios.
```

---

### Épica: Sincronización con Google Calendar

#### User Story 11

```
Como usuario autenticado

Quiero conectar mi cuenta de Google a FlowSync

Para sincronizar mis tareas con mi Google Calendar.
```

**Criterios de aceptación**

```
Given que estoy autenticado y no tengo Google conectado
When autorizo la conexión mediante OAuth con Google
Then mi cuenta de Google queda conectada a FlowSync.

Given una conexión de Google activa
When FlowSync necesita acceder a mi calendario
Then utiliza la autorización OAuth concedida.

Given que mis tokens de Google están almacenados
When otro usuario accede a FlowSync
Then no puede acceder a mis tokens de Google.
```

#### User Story 12

```
Como usuario autenticado con Google Calendar conectado

Quiero que mis tareas con fecha límite aparezcan como eventos en mi Google Calendar

Para ver mis pendientes en el mismo lugar donde gestiono mi tiempo.
```

**Criterios de aceptación**

```
Given que tengo Google Calendar conectado
When creo o tengo una tarea con fecha límite
Then aparece como evento en mi Google Calendar.

Given una tarea con fecha límite ya sincronizada
When cambio su fecha en FlowSync
Then el evento correspondiente en Google Calendar se actualiza.

Given una tarea con fecha límite sincronizada
When la completo o la borro en FlowSync
Then el evento correspondiente en Google Calendar se elimina o se marca según corresponda.

Given que la API de Google no está disponible o devuelve un error
When creo, edito o elimino una tarea en FlowSync
Then la tarea se guarda en FlowSync aunque la sincronización falle y el sistema reintenta más tarde.
```

#### User Story 13

```
Como usuario autenticado con Google Calendar conectado

Quiero desconectar mi cuenta de Google

Para dejar de sincronizar mis tareas con el calendario cuando lo decida.
```

**Criterios de aceptación**

```
Given que tengo Google Calendar conectado
When desconecto mi cuenta de Google
Then FlowSync deja de sincronizar con Google Calendar.

Given que desconecto mi cuenta de Google
When consulto mis tareas en FlowSync
Then las tareas ya creadas siguen existiendo y no se borran.

Given que he desconectado Google
When creo o modifico una tarea con fecha límite
Then no se crean ni actualizan eventos en Google Calendar.
```
