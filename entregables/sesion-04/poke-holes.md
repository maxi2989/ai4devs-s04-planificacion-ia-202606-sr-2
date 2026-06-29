# Poke holes — User Story 1 (Registro con email y contraseña)

Análisis de huecos, supuestos y riesgos para la User Story 1. No reescribe la story; solo lista lo que falta o lo que se asumió.

---

## Supuestos implícitos

- **Formato de email válido**: solo se valida longitud de contraseña; se asume que el email tiene formato correcto (p. ej. contiene `@`, dominio válido).
- **Confirmación de contraseña**: no hay campo ni criterio de "repetir contraseña"; se asume un solo campo o que no hace falta confirmación.
- **Política de contraseña mínima**: "al menos 8 caracteres" implica que no hay requisitos de mayúsculas, números, símbolos ni lista de contraseñas prohibidas.
- **Sesión automática tras registro**: "puedo acceder a FlowSync" sugiere login inmediato con token, no solo "cuenta creada" con paso extra de inicio de sesión (coherente con US2 y el PRD).
- **Sin verificación de email**: el PRD excluye verificación por enlace; se asume cuenta activa al instante y cualquier email (incluso falso o ajeno) puede registrarse.
- **Email como identificador único**: un email = una cuenta; no hay alias, dominios equivalentes ni normalización (p. ej. `user@gmail.com` vs `user+tag@gmail.com`).
- **Case sensitivity del email**: no se define si `User@Mail.com` y `user@mail.com` son la misma cuenta.
- **Idioma y copy**: "error comprensible" y pantalla de bienvenida asumen textos en un idioma concreto (probablemente español) sin criterio de i18n.
- **Canal web**: "formulario de registro" asume UI web responsive, no API pura ni registro por terceros.
- **Pantalla de bienvenida = primera visita post-registro**: no se aclara si un usuario que vuelve a entrar la ve otra vez o solo una vez.

---

## Edge cases no cubiertos

### Email

- Email vacío, solo espacios o con espacios al inicio/final.
- Email con formato inválido (`sin-arroba`, `@.com`, etc.).
- Email en mayúsculas/minúsculas mezcladas respecto a uno ya registrado.
- Email extremadamente largo o con caracteres especiales válidos en RFC pero raros.
- Registro con email de dominio desechable o temporal (no bloqueado en MVP, pero sin criterio).

### Contraseña

- Contraseña vacía o solo espacios.
- Exactamente 7 vs 8 caracteres (límite inclusivo/exclusivo no explicitado en el Given, aunque el PRD dice "al menos 8").
- Contraseña muy larga (límite máximo, truncado, DoS por hash).
- Contraseña igual al email o trivial (`12345678`, `password`).
- Pegado con espacios al final que cuentan o no como caracteres.
- Visibilidad del campo (mostrar/ocultar) y accesibilidad del mensaje de error.

### Formulario y envío

- Doble clic / doble envío del formulario (¿dos cuentas, un error, idempotencia?).
- Envío con campos parcialmente completos.
- Pérdida de conexión o timeout durante el registro.
- Error 5xx del servidor (mensaje genérico vs técnico).
- Usuario ya autenticado que intenta acceder a `/register`.

### Post-registro

- Registro exitoso pero fallo al emitir token o redirigir (cuenta creada pero "no puedo acceder").
- Refresh de la página en la pantalla de bienvenida (¿se repite onboarding?).
- Navegación atrás desde bienvenida al formulario de registro.
- Deep link o URL guardada: ¿a dónde va tras registrarse?

### Seguridad y abuso

- Enumeración de emails ("email ya registrado" revela existencia de cuenta).
- Rate limiting / protección contra registro masivo automatizado (bots).
- CSRF en el formulario (si aplica al stack).
- Almacenamiento seguro de contraseña (hash, no texto plano): requisito NFR del PRD pero no criterio de aceptación de esta story.

---

## Escenarios faltantes

### Validación de entrada

- Email inválido → mensaje claro (el PRD lo menciona en NFR; esta story no).
- Campos obligatorios vacíos (email y/o contraseña).
- Confirmación de contraseña (si el diseño lo incluye).

### Flujo y UX

- Qué ocurre tras "ir al inicio de sesión" cuando el email ya existe (¿email precargado?).
- Carga / estado deshabilitado del botón mientras se procesa el registro.
- Accesibilidad: errores anunciados por lectores de pantalla, foco en el primer error.
- Comportamiento en móvil (teclado email, viewport, teclado que tapa el formulario).

### Integración con otras stories

- Relación explícita con **US2** (login): tras registro, ¿misma sesión que login o flujo distinto?
- Relación con **crear primera tarea** (invitación en bienvenida): no hay criterio si el usuario ignora la invitación o sale sin crear tarea.
- Usuario registrado que nunca vuelve: cuenta huérfana sin consecuencias definidas.

### Datos y persistencia

- Qué datos se guardan además de email/contraseña (fecha de registro, estado de onboarding visto).
- Política de retención o borrado de cuenta (out of scope MVP, pero no mencionado).

### Errores técnicos

- Base de datos no disponible en el momento del registro.
- Violación de unicidad por condición de carrera (dos registros simultáneos con el mismo email).

---

## Dependencias no mencionadas

- **Backend de auth** (`@adonisjs/auth`, tokens de acceso): registro debe crear usuario y emitir token en el mismo flujo que US2.
- **Modelo de usuario** y migraciones (tabla users, índice único en email).
- **Validación** (VineJS u otro): reglas alineadas con API y formulario frontend.
- **Rutas y pantallas**: registro, login, bienvenida/onboarding; enrutamiento protegido post-auth.
- **Diseño UI**: formulario, estados de error, pantalla de bienvenida (copy fijo de "una frase").
- **US2 (login)** y **US3 (logout)** para un flujo coherente de sesión.
- **Story de tareas vacías / crear primera tarea**: la bienvenida enlaza con funcionalidad aún no definida en esta story.
- **Infraestructura**: HTTPS, cookies/headers para tokens, configuración CORS si front y API están separados.

---

## Riesgos no mencionados

- **Cuentas sin verificación de email**: riesgo de typos irrecuperables, spam y suplantación de identidad si alguien registra el email ajeno.
- **Enumeración de usuarios** por mensaje "email ya registrado" (aceptable en MVP, pero riesgo de privacidad).
- **Contraseña débil permitida** (solo 8 caracteres): riesgo de seguridad si no hay rate limit en login (US2).
- **Condición de carrera** en registro duplicado: segundo request podría devolver 500 en lugar del mensaje amigable.
- **Onboarding de una sola vez**: sin flag persistido, refrescar podría mostrar bienvenida repetida o perderla; ambos son bugs de producto.
- **Expectativa vs propuesta de valor**: bienvenida no menciona Google Calendar (diferenciador del PRD); el usuario puede no entender el valor real hasta otra story.
- **Observabilidad**: no hay criterio de logging/métricas de registros fallidos (útil para detectar abuso o bugs).
- **GDPR / consentimiento**: no hay checkbox de términos o política de privacidad (puede ser requisito legal según mercado).

---

## Resumen (hallazgos más relevantes para refinamiento)

La story cubre bien el **happy path**, **email duplicado**, **contraseña corta** y **bienvenida inicial**. Varios supuestos vienen del PRD (sin verificación de email, tokens, mínimo 8 caracteres) pero no están anclados en los criterios de aceptación. Antes de implementar conviene cerrar decisiones explícitas en los puntos siguientes.

### Los cinco gaps más accionables antes de implementar

1. **Validación de email y campos obligatorios** — Añadir criterios Given/When/Then para email con formato inválido, email vacío y contraseña vacía. El PRD ya exige errores comprensibles en validación; esta story solo cubre contraseña corta.

2. **Flujo post-registro (cuenta + sesión + redirección)** — Definir si el registro crea usuario y emite token en un solo paso (como sugiere US2), a qué ruta redirige tras éxito y qué ocurre si la cuenta se crea pero falla la emisión del token o la redirección.

3. **Pantalla de bienvenida (alcance y persistencia)** — Especificar si se muestra solo una vez (flag en usuario), qué pasa al refrescar o volver atrás, el copy exacto de la frase explicativa y cómo funciona la invitación a crear la primera tarea (CTA, dismiss, enlace).

4. **Doble envío y condición de carrera con email duplicado** — Acordar comportamiento ante doble clic en "Registrarse" y dos peticiones simultáneas con el mismo email (idempotencia, mensaje amigable vs error 500).

5. **Errores técnicos y estado de la UI** — Añadir criterios para timeout, pérdida de conexión y error 5xx (mensaje genérico al usuario, sin detalle técnico), más estado de carga/deshabilitación del botón mientras se procesa el registro.
