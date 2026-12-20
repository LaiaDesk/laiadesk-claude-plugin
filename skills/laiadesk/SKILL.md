---
name: laiadesk
description: Usar y configurar LaiaDesk (CRM, ventas, tareas, fichaje, agenda, correo, formularios, campañas, llamadas, redes, web y Google, anuncios, bots de WhatsApp, agentes de IA, documentos e informes) a través del servidor MCP «laiadesk». Úsalo cuando el usuario pida consultar o cambiar algo de su empresa en LaiaDesk, o cifras de su negocio.
---

# LaiaDesk

El servidor MCP `laiadesk` da acceso a la plataforma con **los mismos permisos que el usuario tiene en LaiaDesk**,
en la empresa que eligió al conectarse. Lo que no puede hacer en la web, tampoco aquí.

## Cómo encontrar y usar funciones
- Herramientas directas: listar y crear leads, buscar clientes, tareas, agenda, correo, `informe`, `mis_permisos`.
- Todo lo demás está en el catálogo: `buscar_funciones` (texto = lo que se quiere hacer) → `ver_funcion`
  (parámetros) → `ejecutar` (nombre + argumentos). No inventes nombres: usa siempre los de `buscar_funciones`.
- `company_id` no hace falta: el servidor usa la empresa del acceso.

## Configurar la empresa
- «¿Qué falta por configurar?» → `diagnostico` (veredicto por área y cómo resolverlo). «¿Está todo bien entrenado?» →
  `verificar` (misión, cada bot de WhatsApp, cada agente experto, el agente de LinkedIn y
  las llamadas de voz: qué falta, qué se contradice y qué enlaces a agendas o formularios están rotos).
- Alta desde cero, en este orden (receta completa en `guia(cuenta)`): misión (`mision_generar` → `mision_guardar`),
  correo y calendario (`conectar_cuenta(correo|calendario)`), agenda de reservas (`agenda_crear`), formulario
  (`formulario_crear` → `form_publish`), bot de WhatsApp (`conectar_cuenta(bot_whatsapp)` →
  `bot_whatsapp_generar_entrenamiento` → `aprender_propose_training`), llamadas de voz (`laiatel_objetivo_guardar` →
  `laiatel_entrenamiento_sugerir` → `laiatel_entrenamiento_guardar`, `laiatel_saludo_sugerir`) y `verificar` al final.

## Entrenar agentes (tú eres el entrenador)
- Sabes mucho de la empresa: úsalo, pero solo con datos verificables. Flujo (receta en `guia(entrenamiento)`):
  `entrenamientos_listar` (estado de todos) → `entrenamiento_contexto(tipo, id)` (texto, herramientas reales, datos y
  enlaces válidos, conversaciones reales) → `entrenamiento_proponer` (operaciones pequeñas + `version`) →
  `entrenamiento_probar` (3-5 mensajes realistas) → enseña diferencias y prueba → `entrenamiento_aplicar` con el «sí» del
  usuario → `entrenamientos_listar`. Deshacer: `entrenamiento_deshacer`.
- Tipos: `whatsapp` (project_id), `experto` (id), `laiatel` (id del entrenamiento), `linkedin` ("agente"). Los agentes
  digitales web no se entrenan por aquí.
- Nunca inventes precios, enlaces, teléfonos ni capacidades; si falta un dato, pregúntalo. Una propuesta con errores
  graves (huecos, enlaces rotos, promesas imposibles, proveedores de IA) queda bloqueada: corrígela.
- Las funciones que generan con IA (misión, entrenamientos, formularios, saludos) consumen créditos y NO guardan:
  enseña la propuesta, ajústala con el usuario y guarda después.
- Conectar Google/Meta/YouTube/X/Search Console, correo, calendario o dar de alta un bot: `conectar_cuenta(proveedor)`
  devuelve un enlace que el usuario abre y termina allí. Nunca pidas contraseñas, códigos ni tokens.
- Manual completo: https://mcp.laiadesk.es/manual
- Fichaje y cronómetro de tareas: `fichar_entrada`, `fichar_salida`, `cronometro_iniciar(task_id)`, `cronometro_parar`.

## Cifras e informes
Para preguntas de negocio usa `informe` con `tipo`: `resumen`, `ventas`, `cobros`, `actividad`, `proyectos`,
`leads`, `gastos`, `tickets`, `agenda` o `clientes` (opcional `desde`/`hasta` en AAAA-MM-DD; por defecto los
últimos 30 días). El campo `alcance` indica si son datos de toda la empresa o solo los del usuario. Explica los
números en lenguaje claro y destaca lo que pide acción (vencidos, parados, riesgos).

## Acciones delicadas
Enviar correos o WhatsApp, borrar, publicar, cancelar, facturar…: `ejecutar` devuelve una **propuesta** con
`codigo` y lo que hará. Muéstraselo al usuario y **solo si dice que sí**, llama a `confirmar` con el código.
Caduca a los 10 minutos.

## Permisos
Si una función responde `sin_permiso`, díselo al usuario tal cual (qué permiso falta) y que lo pida al
administrador de su empresa. No intentes conseguir lo mismo con otra función. `mis_permisos` resume qué puede hacer.
