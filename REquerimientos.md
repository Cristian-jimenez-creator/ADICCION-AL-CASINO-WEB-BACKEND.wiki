# Requisitos confirmados del simulador web

## Versión, base y criterio

- **Versión del producto:** Por definir.
- **Base:** decisiones que la persona solicitante confirmó en la conversación y la información consolidada del proyecto.
- **Criterio:** incluir únicamente funciones y reglas confirmadas. Lo que no se ha decidido se marca **Por definir**; no se incorporan recomendaciones como si fueran requisitos ni se afirma eficacia clínica.

## 1. Contexto y objetivo

El proyecto parte de la experiencia de una persona que lleva varios años teniendo dificultades para dejar los casinos online y que ha probado distintos apoyos sin lograr evitar las recaídas. También conoce a otras personas con una situación similar.

La propuesta es una página web con juegos que recuerdan a los casinos, pero que utilizan **créditos ficticios**. El objetivo declarado es ofrecer una alternativa de juego y apoyo para ayudar a reducir el impulso y dejar el hábito de apostar en casinos online.

El proyecto no ha definido ni validado una intervención clínica ni un mecanismo que reduzca la dopamina. Por tanto, este documento registra el objetivo como intención del producto, no como un resultado terapéutico demostrado. El proyecto utiliza créditos ficticios y no contempla apuestas con dinero real.

## 2. Flujo de uso planteado

1. La persona entra a la página web y se registra con nombre, cuenta de Gmail, contraseña y la respuesta a cómo conoció el juego.
2. En su primer ingreso recibe **10.000 créditos ficticios**.
3. Desde el segundo día recibe **4.000 créditos ficticios cada 24 horas**. El periodo de 24 horas comienza con su primer ingreso. Los créditos se suman al saldo acumulado y no hay un saldo máximo definido.
4. El jugador elige uno de los tres juegos: moneda y probabilidad, carrera de rompecabezas o palabra/acertijo.
5. Elige una apuesta de **300, 800 o 2.000 créditos** y publica un reto. Otro jugador puede verlo y unirse con la misma apuesta. Si aún no hay rival, el reto puede quedar esperando.
6. Cuando ambos jugadores están listos para comenzar, se descuentan las dos apuestas. Si el reto no llega a iniciar por falta de rival, cancelación o falla de la página antes del inicio, se devuelven los créditos.
7. Los jugadores compiten según las reglas del juego seleccionado. El ganador recibe las dos apuestas. No hay empate.
8. Durante la interacción, los jugadores pueden usar chat de texto o voz. Pueden silenciar, bloquear o reportar a otro jugador.
9. Al terminar cada partida, se ofrece el video informativo relacionado con los daños de los juegos de azar y un descanso de cinco minutos. El jugador puede continuar sin ver el video completo; si lo ve completo, el descanso se cancela automáticamente.
10. El jugador dispone de un máximo de **90 minutos de juego por cada periodo de 24 horas**. Al alcanzar el límite, la página informa que terminó el tiempo de juego y bloquea nuevas partidas hasta el siguiente periodo.

## 3. Requisitos funcionales

| ID | Requisito confirmado |
|---|---|
| RF-01 | La aplicación deberá ofrecer el simulador mediante una página web. |
| RF-02 | La página deberá permitir el registro con nombre, cuenta de Gmail, contraseña y respuesta a “cómo conociste el juego”. |
| RF-03 | En el primer ingreso, el sistema deberá asignar 10.000 créditos ficticios al jugador. |
| RF-04 | Desde el segundo día, el sistema deberá asignar 4.000 créditos ficticios cada 24 horas. El periodo comienza con el primer ingreso del jugador. La asignación se suma al saldo existente; no hay máximo de saldo definido. |
| RF-05 | El sistema deberá conservar el saldo acumulado y reflejar los créditos obtenidos o perdidos en las partidas. |
| RF-06 | El sistema deberá ofrecer los juegos de moneda y probabilidad, carrera de rompecabezas y palabra/acertijo. |
| RF-07 | Antes de publicar o aceptar un reto, el jugador deberá elegir una apuesta de 300, 800 o 2.000 créditos. |
| RF-08 | El sistema deberá mostrar los retos públicos, con el juego y el importe de la apuesta, para que otro jugador pueda unirse con la misma cantidad. Un reto podrá permanecer en espera si todavía no se une otro jugador. |
| RF-09 | Al comenzar una partida, el sistema deberá descontar las apuestas de ambos jugadores. Si la partida no empieza por falta de rival, cancelación o falla de la página previa al inicio, deberá devolver los créditos. |
| RF-10 | En el juego de moneda, el sistema deberá asignar 50 % de probabilidad a cara y 50 % a sello. El jugador que elige primero toma el lado que selecciona; al otro jugador le corresponde el lado restante. El resultado se determina al azar. |
| RF-11 | En la carrera de rompecabezas, ambos jugadores deberán recibir el mismo rompecabezas en tableros separados. La página deberá mostrar el tablero de cada jugador y el del contrincante. Ganará quien termine primero. Una desconexión o fallo técnico durante este juego implica perder los créditos apostados. |
| RF-12 | En palabra/acertijo, ambos jugadores deberán recibir el mismo reto y responder en espacios separados. El máximo para responder será de 35 segundos. Ganará la primera respuesta correcta recibida por el sistema. Si nadie acierta, la partida continuará hasta que haya un ganador. |
| RF-13 | Al terminar la partida, el ganador deberá recibir las apuestas de ambos jugadores. Si un jugador se desconecta durante una partida, perderá sus créditos apostados. No existe empate. |
| RF-14 | El sistema deberá permitir que el jugador elija continuar jugando y publicar o aceptar otro reto con una de las apuestas disponibles. |
| RF-15 | La página deberá ofrecer chat de texto y chat de voz entre jugadores. |
| RF-16 | El jugador deberá poder silenciar, bloquear y reportar a otro jugador en el chat de texto y de voz. |
| RF-17 | Los reportes deberán enviarse a una base de datos y estar disponibles en un apartado o vista para el administrador. |
| RF-18 | El sistema deberá contabilizar un máximo de 90 minutos de juego por periodo de 24 horas. Al alcanzar el máximo, deberá mostrar un aviso e impedir que el jugador inicie nuevas partidas hasta el siguiente periodo. |
| RF-19 | Al terminar cada partida, la página deberá ofrecer un video informativo relacionado con los daños de los juegos de azar. No será obligatorio verlo completo. El video aún no ha sido seleccionado. |
| RF-20 | Después de cada partida, la página deberá ofrecer un descanso de cinco minutos para respirar antes de continuar jugando. Si el jugador ve completo el video informativo, el descanso deberá cancelarse automáticamente y podrá continuar sin esperar el tiempo restante. Si no lo ve completo, se mantiene el descanso de cinco minutos. |
| RF-21 | La página deberá ofrecer un registro voluntario relacionado con el impulso de jugar, con estas preguntas: “¿Qué estaba pasando justo antes de que sintieras ganas de jugar?”, “¿Qué sentías o pensabas?”, “¿Qué tan fuerte era el impulso?”, “¿Qué hiciste después?”, “¿Algo te ayudó?” y “¿Sientes que este juego te ayuda?”. El formato de respuesta y el lugar de la página donde se abrirá están **Por definir**. |

## 4. Requisitos no funcionales y restricciones confirmadas

| ID | Requisito o restricción |
|---|---|
| RNF-01 | El producto se ofrecerá como una página web. |
| RNF-02 | El juego utilizará créditos ficticios y no dinero real. |

El límite de 90 minutos, las reglas de créditos, las apuestas, los juegos, los mensajes y las funciones de chat son requisitos funcionales porque describen lo que el sistema debe hacer.

No se han confirmado criterios de rendimiento, disponibilidad, seguridad, privacidad, accesibilidad, compatibilidad, copias de respaldo, retención de datos ni tecnologías. Todos quedan **Por definir**; este documento no les asigna valores ni herramientas.

usuario de mongoDB: simulador_backend
contraseña ee mongoDB: q1Y1smRBnkf7Cmaa
URL de mongoDB:mongodb+srv://simulador_backend:<db_password>@cluster0.qn5mrhd.mongodb.net/
