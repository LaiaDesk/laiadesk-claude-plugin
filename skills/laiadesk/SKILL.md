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
- «¿Qué falta por configurar?» → `diagnostico`. Para cada área, `guia(area)` da las funciones y una receta paso a paso
  (web y Google, anuncios, conexiones, agentes y bots, tiempo, correo, CRM…). Manual completo: https://mcp.laiadesk.es/manual
- Conectar Google/Meta/YouTube/X/Search Console: `conectar_cuenta(proveedor)` devuelve un enlace que el usuario abre y
  autoriza («Permitir»). Nunca pidas contraseñas ni tokens de esas cuentas.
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
