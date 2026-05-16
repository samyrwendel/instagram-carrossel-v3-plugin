# 📱🪞 instagram-carrossel-v3 (Cowork Plugin)

Bundle Cowork que junta **duas skills integradas** num único plugin:

- **`instagram-carrossel-v3`** — Cria carrosséis Instagram completos (PNG 1080×1350), HTML deslizável com frame Instagram, copy slide a slide, sistema de cores derivado de UMA cor da marca, tipografia Google Fonts, export via Playwright.
- **`gpt-image-2`** — Gera as imagens dos slides via Codex CLI usando sua assinatura ChatGPT Plus/Pro (zero custo por imagem). Inclui fix MSYS para Windows/Git Bash.

Instalou esse plugin? Você tem o fluxo completo: briefing → copy → cores → **imagens geradas por IA** → HTML → PNG → legenda.

## Instalação no Cowork / Claude Code

### Via Claude Code (slash command)

```
/plugin install instagram-carrossel-v3@samyrwendel/instagram-carrossel-v3
```

### Via marketplace local

1. Clone o repo `samyrwendel/instagram-carrossel-v3-plugin`
2. Adicione o marketplace: `/plugin marketplace add <caminho-local>`
3. Instale: `/plugin install instagram-carrossel-v3`

### Manual (Cowork desktop)

1. Baixe o `.plugin` (zip) do release no GitHub
2. No Cowork, **Settings → Plugins → Import Plugin** → seleciona o arquivo
3. Reinicie a sessão

## Pré-requisitos

| Item | Como verificar | Como instalar |
|---|---|---|
| Codex CLI | `codex --version` | `npm install -g @openai/codex` |
| Codex login | `codex login --check` | `codex login` (browser) |
| ChatGPT Plus/Pro | login mostra o plano | assinar em chat.openai.com |
| Python 3 | `python --version` | Microsoft Store / python.org |
| Playwright (autoinstala) | n/a | a skill instala se faltar |

Sem assinatura ChatGPT? A skill ainda roda em **modo tipográfico puro** — slides sem imagem de fundo, focando em copy + cores + componentes (listicles, tutoriais, citações).

## Como usar

Depois de instalado, basta pedir:

> "faz um carrossel sobre [tema] pra marca [marca]"

A skill `instagram-carrossel-v3` dispara automaticamente, vai te perguntar o briefing (tema, marca, @, cor, tom, público, objetivo, **estratégia de imagens**) e quando chegar na Etapa 8 ela chama `gpt-image-2/scripts/gen.sh` pra gerar as imagens necessárias.

## Estrutura do plugin

```
instagram-carrossel-v3/
├── .claude-plugin/
│   └── plugin.json          ← manifest com metadata
├── skills/
│   ├── instagram-carrossel-v3/
│   │   └── SKILL.md         ← 399 linhas, orquestra o fluxo
│   └── gpt-image-2/
│       ├── SKILL.md
│       └── scripts/
│           ├── gen.sh       ← entry point Bash
│           └── extract_image.py  ← com fix MSYS / Windows
├── README.md
└── LICENSE
```

## Diferenças vs Anthropic v2

| | v2 (anthropic-skills) | **v3 (este plugin)** |
|---|---|---|
| Geração nativa de imagens | ❌ | ✅ via skill companheira |
| Funciona no Windows + Git Bash | ⚠️ (gen.sh quebra) | ✅ (fix MSYS aplicado) |
| Prompts modelo por tipo de slide | ❌ | ✅ Hero, Problema, Solução, etc. |
| Consistência visual entre slides | manual | ✅ `--ref` chaining |
| `BRAND_PRIMARY` nas imagens | ❌ | ✅ injeção automática |
| Modo tipográfico puro como opção | implícito | ✅ explícito |

## Skills incluídas

### `instagram-carrossel-v3` — A skill principal

Cobre 18 etapas do fluxo:

1. Briefing de marca (inclui estratégia visual)
2. Pesquisa e ângulo editorial
3. Sequência (padrão 7, listicle, tutorial, comparação)
4. Estrutura de copy por slide
5. Slide 1 — gancho
6. Sistema de cores derivado
7. Tipografia (Google Fonts)
8. **Imagens — geração via `gpt-image-2` ou upload do usuário**
9. Arquitetura do slide
10. Componentes reutilizáveis
11. Regras de layout
12. Frame Instagram (preview)
13. Validação antes do preview
14. Fluxo de revisão
15. Exportação 1080×1350 via Playwright
16. Legenda e hashtags
17. Estrutura de pastas
18. Entrega final

### `gpt-image-2` — A skill companheira

- Gera imagens via `codex exec --enable image_generation`
- Extrai PNG do session rollout JSONL
- Suporta `--ref` para image-to-image
- Suporta múltiplos `--ref` para composição multi-referência
- Fix MSYS para Windows/Git Bash (aplicado em `extract_image.py`)

## Licença

MIT
