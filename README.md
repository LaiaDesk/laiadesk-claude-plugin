# LaiaDesk para Claude Code (y cualquier cliente MCP)

Usa LaiaDesk —CRM, ventas, tareas, agenda, correo, formularios, campañas, llamadas, redes, documentos e
informes— desde Claude Code, **con tus mismos permisos de LaiaDesk**.

## Instalación (Claude Code)

```
/plugin marketplace add LaiaDesk/laiadesk-claude-plugin
/plugin install laiadesk@laiadesk
```

La primera vez, `/mcp` → **laiadesk** → *Authenticate*: se abre la página de LaiaDesk, entras con tu correo y
contraseña (y código si tienes verificación en dos pasos) y eliges la empresa. Claude Code nunca ve tu contraseña.

Comandos: `/laiadesk:informe ventas`, `/laiadesk:configurar` (alta guiada: misión, correo, agenda, formularios, bots, llamadas), `/laiadesk:verificar` (repaso de calidad de misión y entrenamientos), `/laiadesk:entrenar` (entrena o mejora un agente con prueba antes de aplicar), `/laiadesk:laiadesk`. O simplemente pide: *«¿cómo van las ventas este mes?»*,
*«crea una tarea para revisar el presupuesto de Acme el viernes»*, *«¿qué facturas están vencidas?»*.

## Otros clientes MCP

Servidor remoto (Streamable HTTP + OAuth 2.1): `https://mcp.laiadesk.es/mcp`

```json
{ "mcpServers": { "laiadesk": { "type": "http", "url": "https://mcp.laiadesk.es/mcp" } } }
```

## API REST

Mismas funciones y permisos: documentación en <https://mcp.laiadesk.es/docs>. Crea una clave en
<https://mcp.laiadesk.es/accesos> (usuario y contraseña de LaiaDesk) y úsala como `Authorization: Bearer <clave>`.

```bash
curl -H "Authorization: Bearer $LAIADESK_KEY" https://mcp.laiadesk.es/v1/informes/ventas
curl -H "Authorization: Bearer $LAIADESK_KEY" "https://mcp.laiadesk.es/v1/funciones?texto=crear+tarea"
```

## Seguridad
- Cada acceso es de **un usuario en una empresa** y respeta sus permisos (incluido «solo lo mío»).
- Las acciones delicadas (enviar, borrar, publicar, facturar…) se proponen y necesitan confirmación.
- Los accesos caducan y se cortan cuando quieras en <https://mcp.laiadesk.es/accesos>.
- Cada operación queda registrada.
