---
description: Entrena o mejora un agente de LaiaDesk (bot de WhatsApp, agente experto, llamadas LaiaTel o LinkedIn)
---
Con el servidor MCP `laiadesk`, sigue la receta de `guia(entrenamiento)`:
1. `entrenamientos_listar` y muestra el estado de todos (salud y motivo). Si el usuario no ha dicho qué agente, propón
   el de peor salud.
2. `entrenamiento_contexto(tipo, id)` del elegido. Analiza el texto, las herramientas reales, la muestra de
   conversaciones y la revisión: di en 3-5 puntos dónde falla y qué propones.
3. Pregunta solo lo que no puedas saber (horarios, condiciones, cómo actuar en un caso). No inventes datos.
4. `entrenamiento_proponer` con cambios pequeños; luego `entrenamiento_probar` con 3-5 mensajes realistas.
5. Enseña diferencias y respuestas de prueba. Con el «sí» del usuario, `entrenamiento_aplicar` (pide confirmación).
6. `entrenamientos_listar` para comprobar el resultado.
$ARGUMENTS
