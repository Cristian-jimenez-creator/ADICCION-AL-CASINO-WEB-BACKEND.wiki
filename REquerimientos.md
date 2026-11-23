# Requisitos del simulador web con créditos ficticios

**Revisión:** 23 de noviembre de 2026  
**Alcance:** consolidación de los README y archivos de configuración de Frontend, Backend y Base de datos, junto con las reglas del producto confirmadas durante el proyecto. “Confirmado” significa documentado en los repositorios revisados o solicitado expresamente. No se afirma eficacia clínica.

## 1. Propósito y límites

El sistema ofrece una página para jugar minijuegos entre personas usando créditos ficticios. Busca ofrecer una alternativa de entretenimiento relacionada con la prevención del juego con dinero real. **No recibe apuestas de dinero real, no procesa pagos y los créditos no son dinero.** No se presenta como tratamiento ni como resultado terapéutico validado.

## 2. Requisitos funcionales

| ID | Requisito |
|---|---|
| RF-01 | La persona podrá crear una cuenta con nombre, Gmail, contraseña y respuesta a “cómo conociste el juego”. |
| RF-02 | La persona registrada podrá iniciar sesión y consultar su cuenta mediante autenticación con token. La API protege las operaciones privadas. |
| RF-03 | Una cuenta nueva recibirá 10.000 créditos ficticios. |
| RF-04 | Al cumplirse un ciclo de 24 horas, el jugador podrá reclamar 4.000 créditos diarios. Los ciclos omitidos no se acumulan; la recompensa se suma al saldo. |
| RF-05 | La aplicación mostrará el saldo y lo actualizará después de las operaciones de retos y partidas. |
| RF-06 | El jugador podrá seleccionar moneda y probabilidad, carrera de rompecabezas o palabra/acertijo. |
| RF-07 | Las apuestas permitidas serán 100, 300, 800 y 2.000 créditos ficticios. El jugador debe tener saldo suficiente. |
| RF-08 | El jugador podrá publicar un reto público indicando juego y apuesta. Otro jugador podrá consultar los retos disponibles y unirse con la misma apuesta. |
| RF-09 | Al iniciar el reto se descuentan las apuestas de ambos jugadores. Si el reto se cancela antes de empezar, se devuelve el saldo descontado según el estado de la partida. |
| RF-10 | En moneda, cara y sello tienen 50 % de probabilidad. La interfaz anima el lanzamiento y presenta el resultado determinado por el backend. |
| RF-11 | En rompecabezas, ambos jugadores reciben el mismo reto visual en tableros separados. La interfaz presenta el avance de ambos y gana quien lo completa primero. El contenido procede del banco de rompecabezas del backend. |
| RF-12 | En palabra/acertijo, ambos reciben la misma pista y envían respuestas por separado. La interfaz representa con espacios la longitud de la respuesta. La ronda dura 40 segundos y gana la primera respuesta correcta aceptada por el sistema. El contenido y las respuestas están en español. |
| RF-13 | El jugador podrá enviar una pista adicional durante la ronda de palabra; la pista se comparte con ambos participantes. |
| RF-14 | Al concluir una partida, el ganador recibe el pozo de las dos apuestas. No hay empate. La interfaz presenta el resultado con efectos visuales y sonoros. |
| RF-15 | La actividad diaria tiene un máximo de 90 minutos por periodo de 24 horas. El contador corre durante el uso activo de la aplicación, no solo durante una partida. Al alcanzar el límite, no se permiten nuevas partidas hasta el siguiente periodo. |
| RF-16 | Después de una partida, la aplicación ofrece una pausa de cinco minutos o la opción de ver un video informativo. La música del juego se pausa durante el video. |
| RF-17 | La aplicación permite configurar el video informativo mediante una URL en el frontend. La selección aleatoria de una lista concreta de videos no se considera confirmada por el README. |
| RF-18 | La interfaz ofrece música por minijuego, ajuste de volumen y silencio, y efectos sonoros de resultado. |
| RF-19 | Los participantes podrán intercambiar mensajes de texto durante el reto. |
| RF-20 | Los participantes podrán usar voz mediante señalización de la API y WebRTC. La conexión entre redes requiere configuración ICE pública en el frontend. |
| RF-21 | El jugador podrá silenciar, bloquear o reportar a otro jugador desde la interacción. |
| RF-22 | El sistema guardará reportes y bloqueos para que el backend los gestione. La interfaz actual no incluye una vista de administración de reportes. |
| RF-23 | La aplicación mostrará el estado de conexión con el servidor y permitirá reintentar la consulta cuando el backend tarde en responder. |
| RF-24 | La interfaz se adaptará a computadoras y teléfonos. |
| RF-25 | El backend valida los datos de cuenta: nombre de hasta 80 caracteres, correo electrónico válido, contraseña entre 8 y 120 caracteres y respuesta a cómo conoció el juego de hasta 300 caracteres. |

## 3. Requisitos de datos y persistencia

| ID | Requisito |
|---|---|
| RD-01 | MongoDB almacena las cuentas y el estado de créditos y actividad del jugador. |
| RD-02 | MongoDB almacena retos y estado de partidas, incluidos los datos necesarios para moneda, rompecabezas y palabra. |
| RD-03 | MongoDB almacena mensajes del reto, reportes, bloqueos y registros técnicos de actividad/señalización usados por el backend. |

Las colecciones/documentos identificados en el backend son players, challenges, challenge_messages, player_reports, player_blocks, trigger_logs y rtc_signals. El backend crea o actualiza los documentos; no se incluyen datos reales en el repositorio.
| RD-04 | El backend es el único componente que se conecta a MongoDB. El frontend consulta y modifica datos a través de la API REST. |
| RD-05 | El repositorio de Base de datos contiene configuración local de MongoDB en compose.yaml; no contiene datos de jugadores ni un volcado que haya que importar a Atlas. |
| RD-06 | En desarrollo, MongoDB 8 se inicia con Docker Compose y replica set rs0; el volumen mongo-data conserva datos locales. La aplicación usa transacciones, por lo que se requiere replica set. |

## 4. Integración y despliegue

| ID | Requisito |
|---|---|
| RI-01 | Flujo de producción: navegador → frontend en Vercel → API REST del backend en Render → MongoDB Atlas. |
| RI-02 | El frontend configura VITE_API_URL con la dirección pública del backend. El backend configura APP_CORS_ALLOWED_ORIGIN con el origen del frontend. |
| RI-03 | MONGODB_URI y APP_JWT_SECRET se configuran como secretos del backend en Render; no se guardan en el frontend ni en GitHub. |
| RI-04 | El frontend puede configurar VITE_INFORMATIVE_VIDEO_URL y VITE_WEBRTC_ICE_SERVERS; son valores visibles para el navegador y no deben contener secretos. |
| RI-05 | El backend carga game-content/puzzles.tsv y game-content/word-prompts.tsv; los archivos deben estar disponibles en el despliegue y la ruta puede configurarse con APP_GAME_CONTENT_DIR. |
| RI-06 | MongoDB Atlas debe permitir conexiones de red desde Render y tener un usuario de base de datos autorizado para la aplicación. |
| RI-07 | MongoDB local usa mongodb://localhost:27017/simulador?replicaSet=rs0. En Render se usa la URI de Atlas, nunca localhost. |

## 5. Tecnologías verificadas

- **Frontend:** React 19.3, JavaScript, Vite 7.3.8, ESLint 9, CSS adaptable, HTTP/REST y WebRTC; despliegue en Vercel.
- **Backend:** Java 25, Spring Boot 4.1.2, Spring Web MVC, Spring Security, validación y Spring Data MongoDB; Maven Wrapper y Docker; despliegue en Render.
- **Base de datos:** MongoDB 8.0; Docker Compose para desarrollo local con replica set rs0; MongoDB Atlas para producción.

## 6. API de referencia

El backend documenta rutas para registro e inicio de sesión (/api/auth/register, /api/auth/login), perfil y recompensa (/api/auth/me, /api/auth/daily-reward/claim), actividad (/api/auth/activity/pulse) y retos (/api/challenges/...). También ofrece operaciones de mensajes, voz, reportes y bloqueos. Los métodos y rutas concretos se mantienen en los controladores y la colección Postman del repositorio Backend.

## 7. Restricciones y aspectos no especificados

- No hay dinero real, depósitos, retiros ni pagos.
- No existe un panel de administración en el frontend actual; no se documenta como función disponible.
- Los README consultados no especifican metas cuantitativas de rendimiento, disponibilidad, respaldo/retención ni recuperación de contraseña.
- La señalización de voz no garantiza que WebRTC conecte entre redes: depende de la configuración ICE.
- El repositorio de Base de datos no crea ni configura el cluster de Atlas; Atlas se administra externamente.
- La lista y selección aleatoria de videos solo se considerará confirmada cuando esté configurada en el frontend desplegado.

## 8. Fuentes revisadas

- [README del Frontend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-FRONTEND/blob/main/README.md)
- [README del Backend](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BACKEND/blob/main/README.md)
- [README de Base de datos](https://github.com/Cristian-jimenez-creator/ADICCION-AL-CASINO-WEB-BASE-DE-DATOS/blob/main/README.md)

> Seguridad: no publiques contraseñas, cadenas de conexión ni secretos en esta Wiki. MONGODB_URI y APP_JWT_SECRET deben configurarse solo en Render. La versión anterior de esta página contenía datos de conexión, ya retirados; si la contraseña sigue activa, rótala en Atlas.
