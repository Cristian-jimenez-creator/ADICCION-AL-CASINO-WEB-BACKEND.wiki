# Historias de usuario — Simulador web con créditos ficticios

**Revisión:** 23 de noviembre de 2026. Hay una historia por cada requisito: 38 requisitos (R-01 a R-38) y 38 historias (HU-01 a HU-38). Cada historia referencia el requisito correspondiente con el mismo número. Los créditos son ficticios; no hay dinero real ni pagos.

## Historias de usuario

### HU-01 — Crear cuenta (R-01)
Como visitante, quiero registrarme con mis datos, para usar el simulador.
**Criterio:** el formulario solicita nombre, Gmail, contraseña y cómo conocí el juego.

### HU-02 — Iniciar sesión (R-02)
Como jugador registrado, quiero iniciar sesión de forma autenticada, para consultar mi cuenta y jugar.
**Criterio:** las operaciones privadas requieren un token válido.

### HU-03 — Recibir créditos iniciales (R-03)
Como jugador nuevo, quiero recibir créditos ficticios, para comenzar a jugar.
**Criterio:** la cuenta nueva recibe 10.000 créditos y estos no representan dinero real.

### HU-04 — Reclamar recompensa diaria (R-04)
Como jugador, quiero recibir la recompensa al cumplirse el ciclo diario, para continuar jugando.
**Criterio:** después de 24 horas puedo reclamar 4.000; se acumula al saldo y los ciclos omitidos no se apilan.

### HU-05 — Consultar mi saldo (R-05)
Como jugador, quiero ver mi saldo actualizado, para saber cuántos créditos tengo.
**Criterio:** el saldo refleja las operaciones de retos y partidas.

### HU-06 — Elegir un minijuego (R-06)
Como jugador, quiero elegir entre los juegos disponibles, para decidir cómo competir.
**Criterio:** puedo seleccionar moneda, rompecabezas o palabra/acertijo.

### HU-07 — Elegir una apuesta (R-07)
Como jugador, quiero escoger una apuesta permitida, para publicar o aceptar un reto.
**Criterio:** puedo elegir 100, 300, 800 o 2.000 créditos y necesito saldo suficiente.

### HU-08 — Publicar o unirme a un reto público (R-08)
Como jugador, quiero publicar un reto o unirme a uno visible, para competir con otra persona.
**Criterio:** el reto indica juego y apuesta; quien se une aporta la misma apuesta.

### HU-09 — Empezar o cancelar un reto (R-09)
Como participante, quiero que el saldo se ajuste al estado del reto, para no perder créditos si no comienza.
**Criterio:** las apuestas se descuentan al iniciar; si se cancela antes de comenzar, se devuelven según el estado.

### HU-10 — Jugar a la moneda (R-10)
Como participante, quiero elegir cara o sello y ver el lanzamiento, para conocer el resultado.
**Criterio:** cada lado tiene 50 %; la animación muestra el resultado determinado por el backend.

### HU-11 — Competir en rompecabezas (R-11)
Como participante, quiero armar el mismo rompecabezas que mi rival en mi propio tablero, para competir por terminar primero.
**Criterio:** ambos reciben el mismo reto en tableros separados y gana quien lo completa primero; el banco de retos está en el backend.

### HU-12 — Resolver palabra o acertijo (R-12)
Como participante, quiero resolver el mismo acertijo que mi rival, para ser el primero en responder correctamente.
**Criterio:** hay espacios según la respuesta, contenido en español y 40 segundos; gana la primera respuesta correcta aceptada.

### HU-13 — Compartir una pista (R-13)
Como participante, quiero enviar una pista adicional, para que ambos jugadores puedan verla.
**Criterio:** el sistema muestra la pista adicional a los dos participantes de la ronda.

### HU-14 — Recibir el resultado (R-14)
Como participante, quiero ver quién ganó y cómo quedó el pozo, para entender el resultado.
**Criterio:** el ganador recibe ambas apuestas, no hay empate y la interfaz presenta efectos visuales y sonoros.

### HU-15 — Controlar mi tiempo de juego (R-15)
Como jugador, quiero ver y respetar mi límite de actividad diaria, para gestionar mi tiempo.
**Criterio:** se cuentan hasta 90 minutos de uso activo por periodo de 24 horas, no solo el tiempo en partidas; al agotarse no inicio más retos hasta el siguiente periodo.

### HU-16 — Elegir pausa o video informativo (R-16)
Como jugador que terminó una partida, quiero tomar una pausa o ver el video, para decidir cuándo continuar.
**Criterio:** se ofrece una pausa de cinco minutos o video, y la música se detiene mientras se reproduce el video.

### HU-17 — Configurar el video informativo (R-17)
Como responsable del despliegue, quiero configurar la URL informativa del frontend, para ofrecer el video al terminar.
**Criterio:** la URL se configura en frontend; la selección aleatoria solo se ofrece si se configura una lista de videos.

### HU-18 — Ajustar el audio (R-18)
Como jugador, quiero ajustar o silenciar música y efectos, para controlar el audio.
**Criterio:** hay música por minijuego, control de volumen/silencio y sonidos de resultado.

### HU-19 — Chatear por texto (R-19)
Como participante, quiero intercambiar mensajes de texto, para comunicarme durante el reto.
**Criterio:** los mensajes se asocian a la interacción del reto.

### HU-20 — Usar chat de voz (R-20)
Como participante, quiero conversar por voz, para comunicarme durante la partida.
**Criterio:** la aplicación usa señalización backend y WebRTC; la conexión entre redes puede requerir ICE configurado.

### HU-21 — Silenciar, bloquear o reportar (R-21)
Como jugador, quiero controlar la interacción con otro jugador, para sentirme más seguro en el chat.
**Criterio:** la interfaz ofrece silenciar, bloquear y reportar desde la interacción.

### HU-22 — Guardar reportes y bloqueos (R-22)
Como equipo del proyecto, quiero que backend persista reportes y bloqueos, para conservarlos y gestionarlos.
**Criterio:** se guardan para gestión backend; el frontend actual no ofrece panel administrativo de reportes.

### HU-23 — Esperar al backend y reintentar (R-23)
Como visitante, quiero ver el estado de conexión y poder reintentar, para saber cuándo la aplicación está lista.
**Criterio:** la interfaz comunica que espera al servidor y permite reintentar la consulta si tarda.

### HU-24 — Usar la aplicación en móvil y computador (R-24)
Como jugador, quiero que la interfaz se adapte a mi dispositivo, para usar las funciones en pantallas distintas.
**Criterio:** las vistas son adaptables a teléfonos y computadores.

### HU-25 — Validar datos de registro (R-25)
Como usuario, quiero que se validen los datos que envío, para crear una cuenta con información aceptada por el backend.
**Criterio:** nombre hasta 80 caracteres, correo válido, contraseña de 8–120 caracteres y respuesta hasta 300 caracteres.

### HU-26 — Conservar cuenta, saldo y actividad (R-26)
Como jugador, quiero que se conserve la información de mi cuenta, créditos y actividad, para mantener mi estado entre sesiones.
**Criterio:** el backend persiste esos datos en MongoDB.

### HU-27 — Conservar retos y partidas (R-27)
Como participante, quiero que el estado de mi reto y partida quede guardado, para que el sistema procese el juego.
**Criterio:** MongoDB guarda retos y estado necesario de los tres minijuegos.

### HU-28 — Conservar interacciones (R-28)
Como equipo del proyecto, quiero persistir mensajes, reportes, bloqueos y registros técnicos, para que el backend pueda gestionarlos.
**Criterio:** se almacenan datos en las colecciones players, challenges, challenge_messages, player_reports, player_blocks, trigger_logs y rtc_signals, según el tipo de operación.

### HU-29 — Acceder a datos mediante el backend (R-29)
Como usuario, quiero que el frontend use la API y no acceda directamente a MongoDB, para mantener la arquitectura prevista.
**Criterio:** únicamente el backend abre la conexión a MongoDB.

### HU-30 — Mantener configuración de desarrollo separada (R-30)
Como desarrollador, quiero tener la configuración local en el repositorio de Base de datos, para levantar MongoDB sin publicar datos productivos.
**Criterio:** el repositorio incluye configuración local, no datos reales ni un dump de Atlas.

### HU-31 — Levantar MongoDB local (R-31)
Como desarrollador, quiero iniciar MongoDB local con el replica set requerido, para ejecutar el backend en desarrollo.
**Criterio:** Docker Compose inicia MongoDB 8, replica set rs0 y volumen persistente mongo-data.

### HU-32 — Desplegar los tres componentes (R-32)
Como responsable del despliegue, quiero conectar los servicios alojados, para publicar la aplicación completa.
**Criterio:** el flujo es navegador → Vercel → Render → MongoDB Atlas.

### HU-33 — Configurar URL y CORS (R-33)
Como responsable del despliegue, quiero configurar la URL de API y el origen permitido, para que frontend y backend puedan comunicarse.
**Criterio:** VITE_API_URL apunta a Render y APP_CORS_ALLOWED_ORIGIN permite el dominio de Vercel.

### HU-34 — Proteger secretos de producción (R-34)
Como responsable del despliegue, quiero guardar URI y secreto JWT en la configuración privada, para no exponer credenciales.
**Criterio:** MONGODB_URI y APP_JWT_SECRET se guardan en Render, nunca en frontend, Wiki ni GitHub.

### HU-35 — Configurar video y WebRTC sin secretos (R-35)
Como responsable del despliegue, quiero configurar video e ICE en frontend, para habilitar esas funciones públicas.
**Criterio:** VITE_INFORMATIVE_VIDEO_URL y VITE_WEBRTC_ICE_SERVERS no contienen credenciales ni secretos.

### HU-36 — Cargar contenido de juegos (R-36)
Como jugador, quiero que el backend tenga preguntas y rompecabezas disponibles, para poder jugar esos minijuegos.
**Criterio:** puzzles.tsv y word-prompts.tsv están incluidos/disponibles en game-content; APP_GAME_CONTENT_DIR permite definir su ruta.

### HU-37 — Autorizar acceso de Render en Atlas (R-37)
Como responsable de base de datos, quiero autorizar el backend y crear un usuario de aplicación, para que Render pueda conectarse a Atlas.
**Criterio:** Atlas tiene usuario de base de datos y reglas de red que permiten la conexión del backend.

### HU-38 — Usar la URI según el entorno (R-38)
Como desarrollador, quiero apuntar a la base adecuada según el entorno, para conectar local y producción correctamente.
**Criterio:** local usa mongodb://localhost:27017/simulador?replicaSet=rs0; Render usa la URI de Atlas y no localhost.

## Referencias

- [Lista única de requisitos](REquerimientos)
- [README Frontend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-FRONTEND/blob/main/README.md)
- [README Backend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BACKEND/blob/main/README.md)
- [README Base de datos](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BASE-DE-DATOS/blob/main/README.md)