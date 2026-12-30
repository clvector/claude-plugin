# clvector para Claude Code

Um plugin com duas coisas: o **conector** do clvector (buscar e gravar) e um **hook** que traz a memória automaticamente a cada mensagem. Nada é instalado no computador além do próprio plugin.

## Instalar

Dentro do Claude Code:

```
/plugin marketplace add clvector/claude-plugin
/plugin install clvector@clvector
/mcp
```

No `/mcp`, escolha `clvector`, depois **Authenticate**, e entre com a sua conta do clvector (a mesma do portal). Reinicie o Claude Code.

Se você já tinha adicionado o conector do clvector à mão no Claude Code, remova antes, para não ficar duplicado.

## O que é enviado

Com o plugin ligado, **cada mensagem que você envia no Claude Code vai para o servidor do clvector** (mcp.clvector.com), que procura na sua memória o que tem a ver com ela e devolve ao Claude. Para parar: `/plugin disable clvector@clvector`. **Não cole senhas nem chaves nas mensagens.** [Política de privacidade](https://clvector.com/privacidade/).

Sem o **Authenticate** no `/mcp`, a memória automática não funciona.

## Limites

Vale para o Claude Code. No claude.ai (web e celular) use o conector: o hook não roda lá.

## English

Claude Code plugin: clvector MCP connector plus a `UserPromptSubmit` hook that recalls your memory on every message. Every prompt is sent to mcp.clvector.com; do not paste passwords or keys ([privacy policy](https://clvector.com/privacidade/)). Install with the commands above, then authenticate in `/mcp`.
