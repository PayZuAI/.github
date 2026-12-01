<div align="center">

# PayZu AI

**Ferramental aberto de IA e desenvolvimento da [PayZu](https://payzu.com.br).** Infraestrutura de pagamentos Pix para quem constrói produto.

[Conecte sua IA](https://ia.payzu.com.br) · [Site](https://payzu.com.br) · [Documentação](https://docs.payzu.com.br)

</div>

---

## Projetos

| Projeto | O que faz |
|---|---|
| [payzu-mcp](https://github.com/PayZuAI/payzu-mcp) | Servidor MCP do PayZu Pix. Conecte sua conta ao Claude, Cursor, Windsurf ou qualquer agente de IA e opere por conversa: crie cobranças, consulte saldo, acompanhe transações. |
| [payzu-sdks](https://github.com/PayZuAI/payzu-sdks) | SDKs oficiais do PayZu Pix, gerados do OpenAPI: [Node.js](https://www.npmjs.com/package/@payzu/pix), [Python](https://pypi.org/project/payzu-pix/), [PHP](https://packagist.org/packages/payzu/pix), [Ruby](https://rubygems.org/gems/payzu-pix), [Java](https://central.sonatype.com/artifact/br.com.payzu/payzu-pix) e [Go](https://pkg.go.dev/github.com/PayZuAI/payzu-sdks/go/v4). |

## Sua conta PayZu conversando com IA

Com o [MCP](https://modelcontextprotocol.io) (Model Context Protocol), seu assistente de IA passa a ter acesso direto à sua conta, com o seu token, sob o seu controle.

**No claude.ai ou Claude Desktop** (mais fácil): Configurações → Conectores → *Adicionar conector personalizado* → cole a URL abaixo. Uma página da PayZu abre pedindo autorização. Pronto.

```
https://mcp.payzu.com.br/mcp
```

**No Cursor, VS Code ou Windsurf**: um clique.

[![Install in Cursor](https://img.shields.io/badge/Cursor-Instalar-000000?logo=cursor)](https://cursor.com/en/install-mcp?name=payzu-pix&config=eyJ1cmwiOiJodHRwczovL21jcC5wYXl6dS5jb20uYnIvbWNwIn0%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Instalar-0098FF?logo=githubcopilot)](https://insiders.vscode.dev/redirect/mcp/install?name=payzu-pix&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.payzu.com.br%2Fmcp%22%7D)

**Instalador pro Claude Desktop** (offline/local): baixe o [payzu-mcp-pix.mcpb](https://github.com/PayZuAI/payzu-mcp/releases/latest) e abra o arquivo. O Claude pede só o token.

> O token fica no painel, em [Credenciais](https://web.payzu.com.br/developers/credentials). Guia completo na [documentação](https://docs.payzu.com.br/docs/comece-aqui/mcp).

## Contato

Dúvidas e parcerias: **developer@payzu.com.br**
