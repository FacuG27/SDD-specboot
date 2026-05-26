# Glosario — El Espía del Día

Este archivo es la fuente de verdad de todos los términos del dominio.
Cualquier spec, test o comentario de código usa exactamente estos términos.
Nunca usar sinónimos.

---

## Usuario
Persona registrada en la app con un `username` único. Puede pertenecer a
múltiples grupos al mismo tiempo. Se identifica internamente por un `uuid`.

## Grupo
Colección de entre 3 y 10 usuarios que comparten rondas diarias.
Tiene un nombre visible y un `invite_code` de 6 letras mayúsculas generado
automáticamente. El usuario que lo crea es el `creador` del grupo.

## Miembro
Un usuario que pertenece a un grupo específico. La relación usuario-grupo
se llama membresía y acumula estadísticas históricas: `total_points`,
`times_spy`, `correct_detections`.

## Ronda
Una partida completa dentro de un grupo. Tiene exactamente un espía,
un `topic_normal` y un `topic_spy`. Solo puede haber una ronda activa
por grupo a la vez. Pasa por estos estados en orden:
waiting → answering → voting → reveal → closed

- **waiting**: la ronda fue creada, se espera que todos estén listos.
- **answering**: todos deben enviar su respuesta antes de `closes_at`.
- **voting**: todos respondieron (o venció el timer); se habilita el voto.
- **reveal**: todos votaron (o venció el timer); se muestra el resultado.
- **closed**: la ronda terminó, los puntos fueron acreditados.

## Espía
Exactamente un miembro del grupo por ronda, elegido aleatoriamente
por el servidor. Recibe `topic_spy` en vez de `topic_normal`.
El espía no sabe que es el espía hasta el reveal — solo nota que su
tema es diferente. La identidad del espía nunca se expone en
respuestas de API mientras la ronda esté activa.

## Tema
Par de strings relacionados pero diferentes: `topic_normal` (lo que recibe
la mayoría) y `topic_spy` (lo que recibe el espía). Ejemplo:
`topic_normal = "películas de los 90s"`, `topic_spy = "películas de los 2000s"`.
Los temas viven en la tabla `topics` y se copian a la ronda al crearla.

## Respuesta
Texto libre enviado por un miembro durante el estado `answering`.
Exactamente una por miembro por ronda. No se puede editar una vez enviada.
No se puede enviar fuera del estado `answering`.

## Voto
Acusación de un miembro hacia otro dentro de la misma ronda.
Solo se puede emitir durante el estado `voting`.
Exactamente uno por miembro por ronda.
Un miembro no puede votarse a sí mismo.

## Reveal
Transición del estado `voting` al estado `reveal`. En este momento:
- Se expone la identidad del espía.
- Se muestran todas las respuestas con su autor.
- Se calculan y acreditan los puntos.

## Puntos
Unidad de score acumulada por miembro. Se registran en dos niveles:
- `season_points`: puntos acumulados en la temporada activa. Se resetean
  al iniciar una nueva temporada.
- `total_points`: puntos históricos acumulados en todas las temporadas.
  Nunca se resetean.

## Ad Rewarded
Acción en la que un miembro ve un video publicitario completo a cambio de
un beneficio dentro de la ronda activa. El beneficio se registra en
`ad_events` con el campo `action` indicando qué se desbloqueó.
No se puede usar si la ronda ya está en estado `reveal` o `closed`.

## Invite Code
String de 6 letras mayúsculas generado automáticamente al crear un grupo.
Es único en todo el sistema. Permite a otros usuarios unirse al grupo
sin necesidad de que el creador los agregue manualmente.

## Racha (Streak)
Días consecutivos dentro de una temporada activa en que todos los miembros
del grupo completaron la ronda. Se rompe si al menos un miembro no participó.
La racha se resetea al iniciar una nueva temporada.

## Temporada
Ciclo de 21 días dentro de un grupo. Cada día se juega exactamente una ronda,
lo que da 21 rondas por temporada. Una temporada tiene un número secuencial
dentro del grupo (Temporada 1, Temporada 2, etc.).

Una temporada está `activa` mientras no se completaron las 21 rondas.
Una temporada está `completada` cuando se jugaron las 21 rondas.
Al completarse una temporada, se calcula el campeón del grupo: el miembro
con más `total_points` acumulados durante esa temporada.

Solo puede haber una temporada activa por grupo a la vez.
Una nueva temporada la inicia manualmente el creador del grupo,
o arranca automáticamente 24 horas después de que la anterior se completó.

## Campeón
El miembro con más puntos al finalizar una temporada. En caso de empate,
ambos son campeones. El historial de campeones es visible en el grupo.
