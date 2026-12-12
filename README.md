# Soluto

Agente pessoal com modo **Chat** e modo **Agente**, usando IAs gratuitas:
**Gemini**, **Groq** e **OpenRouter**, com contador de tokens por resposta,
por dia e por IA.

- Gemini: Chat, Agente e pesquisa na internet.
- Groq: Chat e Agente.
- OpenRouter: só Chat nesta versão (o modelo gratuito muda e nem sempre usa ferramentas).

## Publicar
1. Crie um repositório `soluto` no GitHub e envie todos estes arquivos.
2. Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. Abra `https://SEU-USUARIO.github.io/soluto/`.

## Instalar no Android
Abra o link no Chrome → menu ⋮ → **Instalar app** (ou Adicionar à tela inicial).

## Ativar
Cada IA tem a própria chave gratuita, colada em ⚙ dentro do app:

- Gemini: https://aistudio.google.com/apikey
- Groq: https://console.groq.com/keys
- OpenRouter: https://openrouter.ai/keys (modelos com `:free` são gratuitos)

As chaves ficam só no seu aparelho. **Nunca coloque chave no código** —
este repositório é público.

Nos planos gratuitos, as empresas podem usar o conteúdo para melhorar os
produtos: não envie dados sensíveis nem de clientes.

## Tokens
Embaixo de cada resposta aparece quanto ela gastou (entrada, resposta e
total). No topo fica o gasto do dia, e no menu ☰ o gasto separado por IA.
O contador é só deste aparelho; quem manda no limite é a conta de cada IA.

## Gerar APK (depois)
Em https://www.pwabuilder.com cole o link publicado e escolha Android.
