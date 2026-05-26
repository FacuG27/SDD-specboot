# 04 — Sorteo del Espía

## Propósito
Definir el algoritmo de selección aleatoria del espía y las garantías del proceso.

## Estado
Pendiente de especificar.

## Reglas conocidas (preliminares)
- El sorteo SIEMPRE ocurre en la Edge Function `create-round`. Nunca en mobile.
- El espía es elegido aleatoriamente entre los miembros activos del grupo.
- La identidad del espía nunca se expone en respuestas de API mientras la ronda esté activa.
- El tema del espía (`topic_spy`) es diferente al de los demás (`topic_normal`).
- Los temas se seleccionan de la tabla `topics` y se copian a la ronda.

## Ver también
- `00-glosario.md` — Espía, Tema
- `03-rondas.md` — ciclo de vida de rondas
