# Requisitos del simulador web con créditos ficticios

**Revisión:** 23 de noviembre de 2026. Esta es una lista única consolidada a partir de los README/configuración de los repositorios Frontend, Backend y Base de datos, más las reglas confirmadas del producto. Los créditos son ficticios; no hay dinero real, pagos ni una intervención clínica validada.

## Lista única de requisitos

| ID | Área | Requisito |
|---|---|---|
| R-01 | Cuenta | El visitante podrá registrarse con nombre, Gmail, contraseña y respuesta a “cómo conociste el juego”. |
| R-02 | Cuenta | El jugador podrá iniciar sesión; las operaciones privadas de la API requerirán autenticación con token. |
| R-03 | Créditos | Una cuenta nueva recibirá 10.000 créditos ficticios. |
| R-04 | Créditos | Al cumplirse un ciclo de 24 horas, el jugador podrá reclamar 4.000 créditos; los ciclos omitidos no se acumulan y la recompensa se suma al saldo. |
| R-05 | Créditos | La aplicación mostrará el saldo del jugador y lo actualizará según las operaciones de retos y partidas. |
| R-06 | Juegos | El sistema ofrecerá moneda y probabilidad, carrera de rompecabezas y palabra/acertijo. |
| R-07 | Retos | Las apuestas permitidas serán 100, 300, 800 y 2.000 créditos ficticios; el saldo debe ser suficiente. |
| R-08 | Retos | El jugador podrá publicar un reto público con juego y apuesta; otro jugador podrá verlo y unirse con la misma apuesta. |
| R-09 | Retos | Al iniciar el reto se descuentan ambas apuestas; si se cancela antes de comenzar, se devuelve el saldo según el estado del reto. |
| R-10 | Moneda | Cara y sello tendrán 50 % de probabilidad; la interfaz animará el lanzamiento y mostrará el resultado determinado por el backend. |
| R-11 | Rompecabezas | Ambos jugadores recibirán el mismo reto visual en tableros separados; gana quien lo complete primero. Los retos proceden del banco de contenido del backend. |
| R-12 | Palabras | Ambos jugadores recibirán el mismo acertijo y responderán por separado; se mostrarán espacios según la longitud de la respuesta. La ronda dura 40 segundos y gana la primera respuesta correcta aceptada por el sistema. El contenido está en español. |
| R-13 | Palabras | El jugador podrá enviar una pista adicional durante la ronda y ambos participantes podrán verla. |
| R-14 | Partidas | Al concluir, el ganador recibirá el pozo de ambas apuestas; no hay empate. La interfaz presentará el resultado con efectos visuales y sonoros. |
| R-15 | Tiempo | Se limitará la actividad a 90 minutos por periodo de 24 horas; el contador corre durante el uso activo, no solo en partidas. Al agotar el tiempo no se podrán iniciar partidas hasta el próximo periodo. |
| R-16 | Pausa | Tras una partida se ofrecerá una pausa de cinco minutos o la opción de ver un video informativo; la música se pausa durante el video. |
| R-17 | Video | El frontend permitirá configurar la URL del video informativo. La selección aleatoria de una lista de videos requiere que dicha lista esté configurada. |
| R-18 | Audio | La interfaz ofrecerá música por minijuego, control de volumen/silencio y efectos sonoros de resultado. |
| R-19 | Chat | Los participantes podrán intercambiar mensajes de texto durante el reto. |
| R-20 | Voz | Los participantes podrán usar voz con señalización del backend y WebRTC; la conexión entre redes puede requerir servidores ICE configurados en el frontend. |
| R-21 | Interacción | El jugador podrá silenciar, bloquear y reportar a otro jugador desde la interacción. |
| R-22 | Reportes | Backend guardará reportes y bloqueos para su gestión. El frontend actual no ofrece panel de administración de reportes. |
| R-23 | Conexión | El frontend mostrará el estado de conexión con el servidor y permitirá reintentar cuando el backend tarde en responder. |
| R-24 | Interfaz | La interfaz se adaptará a teléfonos y computadores. |
| R-25 | Validación | Backend validará nombre de hasta 80 caracteres, correo válido, contraseña entre 8 y 120 caracteres y respuesta de cómo conoció el juego de hasta 300 caracteres. |
| R-26 | Persistencia | MongoDB conservará cuentas y estado de créditos y actividad de cada jugador. |
| R-27 | Persistencia | MongoDB conservará retos y estado de partidas, incluidos los datos necesarios para los tres minijuegos. |
| R-28 | Persistencia | MongoDB conservará mensajes, reportes, bloqueos y registros técnicos de actividad/señalización usados por el backend. Las colecciones identificadas incluyen players, challenges, challenge_messages, player_reports, player_blocks, trigger_logs y rtc_signals. |
| R-29 | Arquitectura | Solo el backend se conectará a MongoDB; el frontend accederá a los datos mediante la API REST. |
| R-30 | Repositorio BD | El repositorio de Base de datos mantendrá la configuración local de MongoDB; no contendrá datos reales de jugadores ni un volcado de producción para importar a Atlas. |
| R-31 | Desarrollo local | Docker Compose iniciará MongoDB 8 con replica set rs0 y volumen persistente mongo-data; el replica set permite las transacciones que usa el backend. |
| R-32 | Despliegue | El flujo de producción será navegador → frontend Vercel → API backend Render → MongoDB Atlas. |
| R-33 | Despliegue | VITE_API_URL configurará en el frontend la URL pública del backend y APP_CORS_ALLOWED_ORIGIN permitirá el origen del frontend en el backend. |
| R-34 | Seguridad | MONGODB_URI y APP_JWT_SECRET serán secretos configurados en Render; no se incluirán en frontend, Wiki ni GitHub. |
| R-35 | Configuración | VITE_INFORMATIVE_VIDEO_URL y VITE_WEBRTC_ICE_SERVERS son configuración visible al navegador y no deberán contener secretos. |
| R-36 | Contenido | Backend dispondrá de game-content/puzzles.tsv y game-content/word-prompts.tsv en ejecución; APP_GAME_CONTENT_DIR podrá indicar la ruta. |
| R-37 | Atlas | Atlas tendrá un usuario de base de datos autorizado y reglas de red que permitan la conexión del backend en Render. |
| R-38 | Conexión BD | Desarrollo local usará mongodb://localhost:27017/simulador?replicaSet=rs0; Render usará la URI de Atlas, nunca localhost. |

## Tecnologías verificadas

- **Frontend:** React 19.3, JavaScript, Vite 7.3.8, ESLint 9, CSS adaptable, HTTP/REST y WebRTC; Vercel.
- **Backend:** Java 25, Spring Boot 4.1.2, Spring Web MVC, Spring Security, validación, Spring Data MongoDB, Maven Wrapper y Docker; Render.
- **Base de datos:** MongoDB 8.0, Docker Compose y replica set rs0 local; MongoDB Atlas en producción.

## API de referencia

La API documenta operaciones de registro e inicio de sesión (/api/auth/register, /api/auth/login), perfil/recompensa (/api/auth/me, /api/auth/daily-reward/claim), actividad (/api/auth/activity/pulse) y retos (/api/challenges/...). También contempla mensajes, voz, reportes y bloqueos. Las rutas completas están en los controladores y la colección Postman del Backend.

## Límites documentados

No se especifican metas cuantitativas de rendimiento, disponibilidad, respaldo/retención de datos ni recuperación de contraseña. La señalización de voz no garantiza conexión WebRTC entre redes sin configuración ICE. La configuración local de Base de datos no crea ni administra el cluster Atlas.

## Fuentes

- [README Frontend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-FRONTEND/blob/main/README.md)
- [README Backend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BACKEND/blob/main/README.md)
- [README Base de datos](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BASE-DE-DATOS/blob/main/README.md)

> No publiques contraseñas ni URI de conexión aquí. La página anterior tenía una credencial expuesta y ya fue retirada; si todavía está activa, cámbiala en Atlas.
