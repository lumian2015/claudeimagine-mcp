# Claude Imagine — Servidor MCP y Plugin para generar imágenes con Claude
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lumian2015-claudeimagine-mcp-d2544f26/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lumian2015-claudeimagine-mcp-d2544f26)


[English](./README.md) | [한국어](./README.ko.md) | [日本語](./README.ja.md) | **Español** | [Português](./README.pt.md)

Servidor remoto de [Model Context Protocol (MCP)](https://modelcontextprotocol.io) que añade generación y edición de imágenes y video con IA dentro de Claude (`claude.ai`, Claude Desktop y Claude Code), sin necesidad de crear claves API de Google u OpenAI.

> Este es un servidor **independiente y no oficial** basado en [Claude Imagine](https://claudeimagine.com/es). No está afiliado, respaldado ni patrocinado por Anthropic.

- Generador web en español: [Generador de imágenes para Claude — claudeimagine.com/es](https://claudeimagine.com/es)
- Guía completa en español: [¿Claude puede generar imágenes? Límites y cómo lograrlo](https://claudeimagine.com/es/can-claude-generate-images)

## Endpoint MCP

```
https://claudeimagine.com/api/mcp
```

- Transporte: Streamable HTTP
- Autenticación: OAuth 2.1 (PKCE y registro dinámico de clientes) — sin pegar claves API.
- Prueba gratis: **9 créditos al registrarte + 6 créditos extra** en tu primera conexión MCP (válidos 14 días), hasta **15 créditos gratis** sin tarjeta.

## Configuración rápida

**Claude Code — como plugin (recomendado):**

```bash
/plugin marketplace add lumian2015/claudeimagine-mcp
/plugin install claude-imagine@claudeimagine-mcp
```

Después ejecuta `/mcp` para completar el inicio de sesión por navegador una sola vez.

**Claude Code — como conector directo:**

```bash
claude mcp add --transport http claude-imagine https://claudeimagine.com/api/mcp
```

**claude.ai / Claude Desktop:**  
Abre `Customize` → `Connectors` → **+** → `Add custom connector`, pega la URL de arriba e inicia sesión.

## Herramientas disponibles (11 herramientas MCP)

| Herramienta | Qué hace |
| --- | --- |
| `generate_image` | Genera imágenes desde texto. Modelos: `nano-banana-2` (predeterminado, 5 créditos en 1K), `nano-banana-2.1`, `gpt-image-2.6` (desde 3 créditos en 1K, con niveles de calidad y GIF), `gpt-image-2.5`, `seedream-5.5`, `flux-3-image`, `flux-3-klein` y `z-image` (1 crédito). |
| `edit_image` | Edita una imagen existente a partir de URLs de referencia con las mismas opciones de modelo y tamaño. |
| `vectorize_image` | Convierte una imagen fija o PNG/JPG/WebP en un archivo SVG editable (2 créditos). |
| `list_styles` | Lista 24 estilos listos para usar en miniaturas, portadas, carteles y fotos de producto (gratis). |
| `generate_video` | Crea videos desde texto, imagen o clip de referencia (`h3-max-turbo` con primer clip de 5 s en 480p gratis para cuentas elegibles, `grok-imagine`, `seedance-2.5`/`2.0`, `gemini-omni-1.2-flash`, `veo-3.1-fast`, `kling-4.0`, etc.). |
| `plan_product_ad` | Flujo guiado para crear anuncios de producto en imagen y video. |
| `quote_generation` | Cotiza el costo exacto en créditos antes de ejecutar (gratis). |
| `check_generation` | Recupera el resultado de una generación en curso mediante su ID. |
| `list_generations` | Consulta tus generaciones recientes en web y MCP. |
| `list_models` | Lista modelos disponibles y sus costos actuales en créditos. |
| `get_credits` | Consulta tu saldo de créditos disponible. |

Cualquier generación fallida se reembolsa automáticamente.

## ¿Skill o MCP?

Si prefieres un script local para guardar imágenes directamente dentro de tu repositorio desde Claude Code con clave API, consulta [Nano Banana Claude Skill](https://github.com/lumian2015/nano-banana-claude-skill/blob/main/README.es.md). Tanto el Skill como el servidor MCP y el generador web comparten el mismo saldo de créditos.

## Licencia

MIT — consulta [LICENSE](LICENSE).
