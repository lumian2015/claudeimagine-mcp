# Claude Imagine — Servidor MCP e Plugin para fazer o Claude gerar imagens
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lumian2015-claudeimagine-mcp-d2544f26/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lumian2015-claudeimagine-mcp-d2544f26)


[English](./README.md) | [한국어](./README.ko.md) | [日本語](./README.ja.md) | [Español](./README.es.md) | **Português**

Servidor remoto de [Model Context Protocol (MCP)](https://modelcontextprotocol.io) que permite gerar e editar imagens e vídeos com IA diretamente no Claude (`claude.ai`, Claude Desktop e Claude Code), sem precisar criar chaves de API do Google ou da OpenAI.

> Este é um servidor **independente e não oficial** baseado no [Claude Imagine](https://claudeimagine.com/pt). Não é afiliado, endossado nem patrocinado pela Anthropic.

- Gerador web em português: [Claude Gerar Imagens — claudeimagine.com/pt](https://claudeimagine.com/pt)
- Guia completo em português: [O Claude faz imagens? Limites e como gerar](https://claudeimagine.com/pt/can-claude-generate-images)

## Endpoint MCP

```
https://claudeimagine.com/api/mcp
```

- Transporte: Streamable HTTP
- Autenticação: OAuth 2.1 (PKCE e registro dinâmico de clientes) — nenhuma chave API para colar.
- Teste grátis: **9 créditos no cadastro + 6 créditos bônus** na primeira conexão MCP (válidos por 14 dias), até **15 créditos grátis** sem cartão.

## Como conectar

**Claude Code — como plugin (recomendado):**

```bash
/plugin marketplace add lumian2015/claudeimagine-mcp
/plugin install claude-imagine@claudeimagine-mcp
```

Depois execute `/mcp` para concluir o login no navegador uma única vez.

**Claude Code — como conector direto:**

```bash
claude mcp add --transport http claude-imagine https://claudeimagine.com/api/mcp
```

**claude.ai / Claude Desktop:**  
Abra `Customize` → `Connectors` → **+** → `Add custom connector`, cole a URL acima e faça login.

## Ferramentas disponíveis (11 ferramentas MCP)

| Ferramenta | O que faz |
| --- | --- |
| `generate_image` | Gera imagens a partir de texto. Modelos: `nano-banana-2` (padrão, 5 créditos em 1K), `nano-banana-2.1`, `gpt-image-2.6` (a partir de 3 créditos em 1K, com níveis de qualidade e GIF), `gpt-image-2.5`, `seedream-5.5`, `flux-3-image`, `flux-3-klein` e `z-image` (1 crédito). |
| `edit_image` | Edita uma imagem existente a partir de URLs de referência com as mesmas opções de modelo e resolução. |
| `vectorize_image` | Converte uma imagem fixa ou PNG/JPG/WebP em um arquivo SVG editável (2 créditos). |
| `list_styles` | Lista 24 estilos prontos para thumbnails, capas de livros, cartazes e fotos de produto (grátis). |
| `generate_video` | Cria vídeos a partir de texto, imagem ou clipe de referência (`h3-max-turbo` com 1º clipe de 5 s em 480p grátis para contas elegíveis, `grok-imagine`, `seedance-2.5`/`2.0`, `gemini-omni-1.2-flash`, `veo-3.1-fast`, `kling-4.0`, etc.). |
| `plan_product_ad` | Fluxo guiado para criar anúncios de produto em imagem e vídeo. |
| `quote_generation` | Mostra o custo exato em créditos antes de gerar (grátis). |
| `check_generation` | Recupera o resultado de uma geração em andamento pelo ID. |
| `list_generations` | Consulta suas gerações recentes na web e no MCP. |
| `list_models` | Lista modelos disponíveis e seus custos atualizados em créditos. |
| `get_credits` | Consulta seu saldo de créditos atual. |

Gerações com falha são reembolsadas automaticamente.

## Skill ou MCP?

Se preferir um script local para salvar imagens direto no repositório pelo Claude Code usando chave API, veja a [Nano Banana Claude Skill](https://github.com/lumian2015/nano-banana-claude-skill/blob/main/README.pt.md). O servidor MCP, a Skill e o gerador web usam o mesmo saldo de créditos.

## Licença

MIT — veja [LICENSE](LICENSE).
