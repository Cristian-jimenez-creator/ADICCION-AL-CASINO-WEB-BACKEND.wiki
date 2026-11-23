# Historias de usuario — Simulador web con créditos ficticios

**Revisión:** 23 de noviembre de 2026  
Estas historias corresponden a la especificación [REquerimientos](REquerimientos). Se basan en el funcionamiento documentado en los tres repositorios y en las reglas del producto confirmadas. Los créditos son ficticios; no hay dinero real ni pagos.

## Épica 1: Cuenta, saldo y límites

### HU-01 — Crear cuenta e ingresar
**Como** visitante, **quiero** registrarme con nombre, Gmail, contraseña y cómo conocí el juego, y luego iniciar sesión, **para** usar el simulador.

**Criterios de aceptación**
- El formulario solicita esos cuatro datos y valida nombre (máximo 80 caracteres), correo válido, contraseña (8–120 caracteres) y respuesta (máximo 300 caracteres).
- Una cuenta creada permite iniciar sesión; las operaciones privadas de la API requieren autenticación.
- No se afirma que haya verificación del correo ni recuperación de contraseña; no están documentadas.

### HU-02 — Recibir créditos ficticios
**Como** jugador, **quiero** recibir créditos iniciales y una recompensa diaria, **para** participar sin usar dinero real.

**Criterios de aceptación**
- La cuenta nueva inicia con 10.000 créditos.
- Al cumplirse un ciclo de 24 horas se pueden reclamar 4.000 créditos, que se suman al saldo.
- Los ciclos no reclamados no se acumulan. La aplicación refleja la recompensa en el saldo.

### HU-03 — Consultar saldo y tiempo disponible
**Como** jugador, **quiero** ver mis créditos y el tiempo de actividad restante, **para** saber qué puedo hacer en la sesión.

**Criterios de aceptación**
- El saldo se actualiza al apostar, ganar o perder.
- Se contabilizan hasta 90 minutos por periodo de 24 horas durante el uso activo de la aplicación, no solo durante una partida.
- Al llegar al límite, el sistema impide comenzar nuevas partidas hasta el siguiente periodo.

## Épica 2: Retos y minijuegos

### HU-04 — Elegir juego y apuesta
**Como** jugador, **quiero** elegir uno de los tres minijuegos y una apuesta permitida, **para** publicar o aceptar un reto.

**Criterios de aceptación**
- Están disponibles moneda y probabilidad, carrera de rompecabezas y palabra/acertijo.
- Las apuestas son 100, 300, 800 y 2.000 créditos; no puedo apostar más que mi saldo.

### HU-05 — Publicar y unirme a un reto
**Como** jugador, **quiero** publicar un reto público o unirme a uno disponible, **para** competir con otra persona.

**Criterios de aceptación**
- El reto indica el juego y la apuesta.
- El segundo jugador se une con la misma apuesta.
- Si aún no hay contrincante, el reto puede quedar en espera.
- La apuesta se descuenta cuando el reto comienza; si se cancela antes de empezar, se devuelve según el estado del reto.

### HU-06 — Jugar moneda
**Como** participante, **quiero** elegir cara o sello y ver el lanzamiento, **para** conocer visualmente el resultado de la ronda.

**Criterios de aceptación**
- Cara y sello tienen 50 % de probabilidad.
- El resultado válido lo determina el backend; la animación muestra ese resultado y después quién ganó.
- Se reproducen los efectos de sonido configurados.

### HU-07 — Competir en rompecabezas
**Como** participante, **quiero** resolver mi tablero mientras veo el progreso del contrincante, **para** competir por terminar primero.

**Criterios de aceptación**
- Ambos reciben el mismo rompecabezas en tableros separados.
- El ganador es quien completa primero.
- Los rompecabezas se cargan desde el contenido suministrado al backend. Si falta contenido válido, este minijuego no puede ofrecer sus retos.

### HU-08 — Competir en palabra o acertijo
**Como** participante, **quiero** recibir una pista compartida y responder, **para** intentar acertar antes que el otro jugador.

**Criterios de aceptación**
- Ambos reciben la misma pista; cada uno responde en su espacio.
- Se muestran espacios según la longitud de la respuesta y el contenido está en español.
- La ronda tiene 40 segundos y gana la primera respuesta correcta recibida por el sistema.
- El jugador puede enviar una pista adicional y ambos participantes la ven.
- Las preguntas y respuestas se cargan desde el contenido de palabras del backend.

### HU-09 — Aplicar el resultado
**Como** participante, **quiero** que el saldo se ajuste de acuerdo con el resultado, **para** que el pozo se entregue correctamente.

**Criterios de aceptación**
- Al comenzar, se descuentan ambas apuestas.
- El ganador recibe el pozo de las dos apuestas; no hay empate.
- La interfaz presenta una animación y un sonido de resultado. Son efectos visuales; el resultado depende de la lógica del juego.

## Épica 3: Comunicación y seguridad entre jugadores

### HU-10 — Conversar durante el reto
**Como** participante, **quiero** comunicarme por texto o voz, **para** interactuar durante la partida.

**Criterios de aceptación**
- El chat de texto intercambia mensajes asociados al reto.
- La voz usa señalización del backend y WebRTC.
- Para conectar dispositivos en distintas redes puede requerirse configurar ICE en el frontend; que la señalización responda no garantiza por sí sola que el audio conecte.

### HU-11 — Silenciar o bloquear
**Como** jugador, **quiero** silenciar o bloquear a otro jugador, **para** controlar la interacción.

**Criterios de aceptación**
- La interfaz ofrece controles de silenciar y bloquear.
- La decisión se guarda/gestiona mediante el backend.
- El efecto sobre partidas ya iniciadas no se especifica en la documentación consultada.

### HU-12 — Reportar una interacción
**Como** jugador, **quiero** reportar a otro jugador, **para** que el backend registre el reporte.

**Criterios de aceptación**
- El reporte se envía y persiste en MongoDB.
- La interfaz actual no proporciona un panel administrativo para revisar reportes; no se incluye esa pantalla como capacidad disponible.

## Épica 4: Pausa, contenido y experiencia

### HU-13 — Tomar una pausa al terminar
**Como** jugador que termina una partida, **quiero** ver una pausa de cinco minutos o un video informativo, **para** decidir cuándo volver a jugar.

**Criterios de aceptación**
- Al terminar se muestra el descanso de cinco minutos y la opción de video informativo configurado.
- La música se pausa mientras se reproduce el video.
- El comportamiento exacto de selección aleatoria de varios videos solo aplica si esa lista está configurada en el frontend.

### HU-14 — Ajustar música y sonidos
**Como** jugador, **quiero** ajustar o silenciar la música y escuchar efectos de resultado, **para** controlar el audio de la experiencia.

**Criterios de aceptación**
- La interfaz ofrece control de volumen y silencio.
- La música cambia según el minijuego y puede pausarse para el video.
- Los sonidos de ganar o perder acompañan la presentación del resultado.

### HU-15 — Usar la aplicación en diferentes pantallas
**Como** jugador, **quiero** que las pantallas de cuenta, retos y partidas se adapten a teléfono y computador, **para** usar el simulador desde ambos.

**Criterios de aceptación**
- La interfaz es adaptable y conserva las acciones de juego en móvil y escritorio.
- Después de publicar cambios, el navegador puede necesitar actualizar recursos almacenados en caché.

## Épica 5: Operación técnica que sostiene las historias

### HU-16 — Guardar la información de la aplicación
**Como** equipo del proyecto, **quiero** que el backend guarde cuentas, saldo, retos, partidas, mensajes, reportes y bloqueos en MongoDB, **para** conservar el estado del simulador.

**Criterios de aceptación**
- El frontend se comunica solo con la API REST; el backend es el único que accede a MongoDB.
- El repositorio de Base de datos ofrece MongoDB 8 local con Docker Compose y replica set rs0 para desarrollo.
- La configuración local no contiene datos de producción; Atlas es el almacenamiento de producción y se conecta mediante secreto de Render.

### HU-17 — Mantener conectados los componentes
**Como** equipo del proyecto, **quiero** configurar las direcciones y credenciales por entorno, **para** desplegar el frontend, backend y base de datos por separado.

**Criterios de aceptación**
- El flujo es navegador → Vercel → API en Render → MongoDB Atlas.
- VITE_API_URL y APP_CORS_ALLOWED_ORIGIN apuntan a los dominios correspondientes.
- MONGODB_URI y APP_JWT_SECRET se mantienen como secretos en Render; no se publican en la Wiki ni en el frontend.
- El backend tiene disponibles sus archivos TSV de rompecabezas y palabras en el despliegue.

## Referencias

- [Requisitos consolidados](REquerimientos)
- [README Frontend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-FRONTEND/blob/main/README.md)
- [README Backend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BACKEND/blob/main/README.md)
- [README Base de datos](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BASE-DE-DATOS/blob/main/README.md)
