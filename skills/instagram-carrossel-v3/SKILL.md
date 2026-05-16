---
name: instagram-carrossel-v3
description: Cria carrosséis para Instagram de alta qualidade com previews HTML deslizáveis, slides prontos para exportação em PNG 1080×1350px e geração nativa de imagens via gpt-image-2 (ChatGPT subscription, sem custo extra). Cobre o fluxo completo - briefing de marca, pesquisa de ângulo editorial, copy slide a slide, sistema de cores e tipografia, GERAÇÃO DE IMAGENS POR IA via Codex CLI, componentes visuais, geração do HTML, preview com frame estilo Instagram, exportação via Playwright e geração de legenda. Use esta skill SEMPRE que o usuário pedir para criar, gerar, montar ou desenhar carrossel para Instagram, slides para Instagram, "fazer carrossel", "exportar slides", post multi-imagem para Instagram, ou qualquer conteúdo visual sequencial para Instagram - mesmo sem mencionar "carrossel" ou "skill" explicitamente. Também acionar para pedidos como "criar post com vários slides", "design de carrossel", "carrossel sobre X" ou "post deslizável". v3 integra geração nativa de imagens.
license: MIT
version: 3.0.0
requires:
  - gpt-image-2
---

# Gerador de Carrossel para Instagram — v3

Produz carrosséis em HTML totalmente independentes e deslizáveis, onde cada slide já está pronto para exportação como PNG de 1080×1350px para o Instagram.

**Novo na v3:** geração nativa de imagens via `gpt-image-2` (skill companheira). Sem precisar uploadar fotos — o agente gera as imagens de fundo, hero shots, produtos e cenas usando a assinatura ChatGPT do usuário (custo zero por imagem).

A skill cobre estratégia, copy, design, geração de imagens, preview interativo, revisão, exportação em PNG e geração de legenda. Não pule etapas, exceto quando o usuário já tiver fornecido explicitamente as informações necessárias.

---

## Dependência: skill `gpt-image-2`

Esta skill **requer** a `gpt-image-2` instalada. Verifique no início da sessão:

```bash
# Em ambiente Bash / macOS / Linux
ls ~/.agents/skills/gpt-image-2/scripts/ 2>/dev/null || \
  ls ~/.claude/skills/gpt-image-2/scripts/ 2>/dev/null
```

```powershell
# Em PowerShell / Windows
Test-Path "$HOME\.agents\skills\gpt-image-2\scripts" -or `
  Test-Path "$HOME\.claude\skills\gpt-image-2\scripts"
```

Se a `gpt-image-2` não estiver presente, peça ao usuário para instalar antes de prosseguir:

```
npx skills add samyrwendel/gpt-image-2
```

Caso o usuário não tenha a assinatura ChatGPT Plus/Pro ou o Codex CLI, ainda é possível usar a skill em modo "sem imagens" — slides tipográficos puros (Etapa 8 alternativa).

---

## Princípio Central

O carrossel precisa ser bonito, legível e útil. Design premium não compensa copy genérica. Cada carrossel deve ter:

- um gancho forte no primeiro slide;
- uma promessa clara;
- progressão lógica entre os slides;
- pelo menos uma informação concreta, exemplo real, dado, nome, caso ou referência específica;
- CTA coerente com o objetivo;
- visual consistente com a marca;
- imagens (quando usadas) coerentes em estilo entre slides;
- slides prontos para exportação individual.

Evite frases genéricas, motivacionais vazias ou clichês como:

- "conteúdo de valor";
- "o segredo para...";
- "você precisa saber disso";
- "transforme sua vida";
- "não cometa esse erro" sem explicar o erro;
- promessas vagas sem mecanismo claro.

---

# Etapa 1: Levantar Informações da Marca

Antes de gerar qualquer coisa, pergunte ao usuário caso ainda não tenha informado.

## Briefing mínimo obrigatório

Se o usuário disser apenas "faz um carrossel sobre X", pergunte antes de criar:

1. Tema do carrossel;
2. Nome da marca — aparece no primeiro e no último slide;
3. @ do Instagram — exibido no cabeçalho do frame e nos slides quando aplicável;
4. Cor principal da marca — código hex ou descrição para escolher uma cor coerente;
5. Tom de voz — profissional, descontraído, divertido, impactante, minimalista, técnico, premium etc.;
6. Público-alvo — iniciante, intermediário, avançado, comprador, lead frio, cliente atual etc.;
7. Objetivo do post — salvar, comentar, compartilhar, vender, gerar autoridade, levar para DM, educar ou aquecer audiência.
8. **NOVO — Estratégia visual de imagens:**
   - "Quer que eu gere imagens com IA pros slides? (gpt-image-2, sem custo extra na sua assinatura ChatGPT)"
   - Opções: (a) Sim, gerar imagens para todos os slides aplicáveis; (b) Sim, apenas para slides específicos; (c) Não, carrossel tipográfico puro; (d) Tenho imagens próprias para usar.

## Briefing avançado opcional

Pergunte ou use apenas se o usuário fornecer:

- Logotipo — caminho SVG, imagem, inicial da marca, ou pular;
- Preferência de fonte — consultar a tabela de tipografia abaixo ou usar Google Fonts específica;
- Imagens próprias — foto de perfil, prints, fotos de produto, screenshots, depoimentos etc.;
- **Estilo visual das imagens geradas** — fotografia / ilustração / 3D render / aquarela / minimalista / etc.;
- **Direção de arte** — referência de Instagram, Pinterest, ou exemplo concreto;
- Idioma dos slides — padrão: Português (BR), salvo indicação contrária;
- Formato do carrossel — padrão de 7 slides ou sequência alternativa;
- CTA específico;
- Site, portfólio, landing page ou materiais visuais da marca;
- Referência visual de estilo.

Caso o usuário forneça URL do site ou materiais visuais da marca, extraia cores, estilo, linguagem visual, tom e hierarquia visual a partir deles.

Se informações visuais da marca estiverem ausentes, proponha uma direção visual simples, mas avise que é uma escolha inferida.

---

# Etapa 2: Pesquisa de Contexto e Ângulo Editorial

(Igual à v2 — mantida)

Antes de escrever o carrossel, faça uma pesquisa rápida quando o tema puder depender de contexto recente, tendência, comportamento de mercado, produto, notícia, lançamento, atualização, dado ou referência atual.

Busque:

- o que está em alta nos últimos 30 dias no nicho;
- termos, produtos, nomes, debates ou formatos que estão sendo discutidos;
- lançamentos, virais, polêmicas, mudanças, atualizações ou releases relevantes;
- dados, benchmarks ou exemplos concretos que possam fortalecer o conteúdo.

Use a pesquisa para escolher um ângulo editorial. Não use pesquisa apenas como enfeite: ela deve influenciar o gancho, um exemplo, uma comparação, uma objeção ou um dado do carrossel.

## Ângulos editoriais disponíveis

1. **Tendência** — conecta algo atual ao nicho.
2. **Tutorial** — entrega um passo a passo aplicável.
3. **Curiosidade** — revela algo pouco conhecido, histórico ou contraintuitivo.
4. **Comparação** — coloca duas opções, métodos ou caminhos lado a lado.
5. **Erro comum** — desmonta uma prática ruim com explicação prática.
6. **Opinião forte** — defende uma tese clara e útil.

No topo do arquivo HTML, como comentário, registre: abordagem usada, contexto/fonte da pesquisa, tema do dia, público-alvo, objetivo do post, **estratégia visual de imagens (gerar / não gerar / quais slides)**.

---

# Etapa 3: Escolher a Sequência do Carrossel

(Igual à v2 — Padrão 7 slides, Listicle, Tutorial, Comparação)

| # | Tipo (Padrão) | Fundo | Função |
|---|---|---|---|
| 1 | Hero | LIGHT_BG | Gancho |
| 2 | Problema | DARK_BG | Dor |
| 3 | Solução | Gradiente da marca | Resposta |
| 4 | Features | LIGHT_BG | O que você recebe |
| 5 | Detalhes | DARK_BG | Profundidade |
| 6 | Como funciona | LIGHT_BG | Passos |
| 7 | CTA | Gradiente da marca | Chamada de ação |

---

# Etapa 4 a Etapa 7

(Igual à v2 — copy por slide, slide 1 gancho, sistema de cores, tipografia. Mantidas integralmente.)

A única adição relevante:

- **A cor principal da marca (`BRAND_PRIMARY`) será injetada nos prompts de geração de imagens** na Etapa 8 para garantir coerência visual entre as imagens geradas e a paleta dos slides.

---

# Etapa 8: Imagens dos Slides (REESCRITA na v3)

Esta é a etapa central da v3. Substitui completamente a Etapa 8 da v2.

## 8.1 — Decisão por slide

Para cada slide, decida (com base na Etapa 3 e no briefing):

- **TIPOGRÁFICO PURO** — sem imagem de fundo. Usa apenas LIGHT_BG / DARK_BG / gradiente da marca. Recomendado para: listicles, tutorial puro com componentes, citações.
- **IMAGEM DE FUNDO (full-bleed)** — imagem ocupa todo o slide com overlay para contraste. Recomendado para: Hero, CTA, slides emocionais.
- **IMAGEM DESTAQUE (focal)** — imagem em região específica do slide (1/3, 1/2 ou caixa central) ao lado do texto. Recomendado para: produtos, comparação, "antes/depois".
- **IMAGEM DO USUÁRIO** — foto fornecida pelo usuário (logo, produto real, screenshot). Trate como na v2 (próxima sub-seção).

Documente a decisão de cada slide em comentário HTML no topo do `carousel.html`:

```html
<!--
SLIDE 1: Hero | IMAGEM DE FUNDO | "scene of person scrolling phone..."
SLIDE 2: Problema | TIPOGRÁFICO PURO
SLIDE 3: Solução | IMAGEM DESTAQUE | "product card mockup on..."
...
-->
```

## 8.2 — Gerar imagens via `gpt-image-2`

Para cada slide marcado como IMAGEM DE FUNDO ou IMAGEM DESTAQUE:

### Localização do script

A skill `gpt-image-2` está em uma destas pastas (verifique nessa ordem):

- `~/.agents/skills/gpt-image-2/scripts/` (instalação via `npx skills`)
- `~/.claude/skills/gpt-image-2/scripts/` (Claude Code symlink)

O entry point é:

- `scripts/gen.sh` (versão original, Bash)
- `scripts/generate.py` (versão cowork, Python, multi-backend) — preferida se existir

### Chamada — versão Python (preferida)

```bash
python3 ~/.agents/skills/gpt-image-2/scripts/generate.py \
  --prompt "<PROMPT MONTADO conforme 8.3>" \
  --out "<pasta-do-carrossel>/imagens/slide-NN.png" \
  --size 1024x1280
```

Em PowerShell:

```powershell
python "$HOME\.agents\skills\gpt-image-2\scripts\generate.py" `
  --prompt "<PROMPT MONTADO conforme 8.3>" `
  --out "<pasta-do-carrossel>\imagens\slide-NN.png" `
  --size 1024x1280
```

### Chamada — versão Bash (fallback)

```bash
bash ~/.agents/skills/gpt-image-2/scripts/gen.sh \
  --prompt "<PROMPT MONTADO conforme 8.3>" \
  --out "<pasta-do-carrossel>/imagens/slide-NN.png" \
  --timeout-sec 300
```

### Consistência visual entre slides

Para manter o mesmo personagem, produto ou estilo entre slides:

1. Gere a primeira imagem normalmente.
2. Para as próximas, passe a primeira como referência:

```bash
python3 generate.py \
  --prompt "<prompt do slide 2, manter mesmo estilo da referência>" \
  --ref "<pasta>/imagens/slide-01.png" \
  --out "<pasta>/imagens/slide-02.png"
```

## 8.3 — Template de prompt para imagens

Sempre monte o prompt seguindo esta estrutura:

```
<ASSUNTO/CENA do slide>,
<ESTILO VISUAL: photography | illustration | 3D render | watercolor | flat | minimal | editorial>,
color palette dominated by <BRAND_PRIMARY em palavras, ex: "warm terracotta and cream">,
<ATMOSFERA: soft natural lighting | dramatic | studio | golden hour | etc.>,
<COMPOSIÇÃO: shallow depth of field | shot on 35mm | overhead view | etc.>,
<NEGATIVE SPACE: negative space on the left/right/top/bottom for text overlay> (se necessário),
no text, no logos, no watermarks
```

**Sempre inclua `no text, no logos, no watermarks` no final** — evita que o GPT Image 2 desenhe texto que vai brigar com o copy do slide.

### Prompts modelo por tipo de slide

| Tipo de slide | Prompt base |
|---|---|
| **Hero (gancho)** | `lifestyle scene representing <TEMA>, <ESTILO> style, dominated by <COR>, soft natural lighting, shallow depth of field, negative space top for headline overlay, no text, no logos` |
| **Problema (dor)** | `conceptual photo evoking <DOR>, <ESTILO> style, muted <COR> palette, low-key lighting, slight motion blur, negative space for text, no text, no logos` |
| **Solução** | `clean product shot or icon representing <SOLUÇÃO>, <ESTILO> style, vibrant <COR>, studio lighting, geometric composition, centered subject, no text, no logos` |
| **Features** | (tipográfico puro — não gerar) |
| **Detalhes** | `close-up macro of <DETALHE>, <ESTILO> style, <COR> accent, dramatic lighting, high contrast, no text, no logos` |
| **Como funciona** | (tipográfico puro com passos numerados — não gerar) |
| **CTA** | `aspirational scene representing <RESULTADO>, <ESTILO> style, bright <COR>, warm cinematic lighting, wide composition, negative space center for CTA, no text, no logos` |

## 8.4 — Imagens fornecidas pelo usuário (mantido da v2)

Quando o usuário fornecer o caminho de um arquivo de imagem (`/home/user/foto.png`, `C:\Users\samyr\produto.png`, etc.):

### Regras invioláveis

- Nunca use caminhos relativos como `foto.png`.
- Nunca use `background: url(filepath)`.
- Sempre incorpore imagens como `data:` URI em base64.
- Sempre gere o HTML via Python usando `Path.write_text()` ou `open().write()`.
- Nunca use heredoc em shell para injetar base64.
- Sempre verifique o formato real do arquivo com `file`, porque a extensão pode mentir.

### Passo a passo: incorporar uma imagem (gerada ou do usuário)

```python
import base64
from pathlib import Path

img_path = Path('caminho/para/imagem.png')
mime = 'image/png'  # confirme com `file` se for outra extensão
b64 = base64.b64encode(img_path.read_bytes()).decode()
data_uri = f'data:{mime};base64,{b64}'
```

### Aplicar como fundo do slide

```html
<img src="{data_uri}"
     style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover;z-index:0;">
<div style="position:absolute;inset:0;background:rgba(255,255,255,0.35);z-index:1;"></div>
<!-- conteúdo do slide aqui, z-index:2 -->
```

Para slides escuros, use overlay `rgba(0,0,0,0.45)`.

Todo conteúdo do slide precisa ter `z-index:2` ou maior.

## 8.5 — Pasta de imagens do carrossel

Crie a sub-pasta `imagens/` dentro da pasta do carrossel ANTES de gerar:

```
carrossel-<slug>-<AAAA-MM-DD>/
  imagens/
    slide-01.png   ← gerada via gpt-image-2 ou fornecida pelo usuário
    slide-03.png
    slide-07.png
  carousel.html
  slides/
    slide_01.png   ← export final 1080×1350 via Playwright
    ...
  legenda.txt
  metadata.json
```

## 8.6 — Erros frequentes e soluções

| Erro | Causa | Solução |
|---|---|---|
| `IMAGE_NOT_FOUND_IN_SESSION` (gen.sh) | Path MSYS no Windows + Python interpreter | Use `samyrwendel/gpt-image-2` v1.0.1+ (com fix) ou versão Python (`generate.py`) |
| `codex CLI not found` | Codex CLI não instalado | `npm install -g @openai/codex` e depois `codex login` |
| Imagem com texto/letras indesejadas | Prompt sem instrução negativa | Adicione `no text, no logos, no watermarks` no final do prompt |
| Imagens inconsistentes entre slides | Cada slide gerado independente | Use `--ref` da primeira como referência das seguintes |
| Overlay invisível | Esqueceu `z-index` no conteúdo | Conteúdo sempre `z-index:2`, overlay `z-index:1`, imagem `z-index:0` |
| Cor da imagem brigando com paleta da marca | Prompt sem cor | Inclua "color palette dominated by <COR>" no prompt |

---

# Etapa 9 a Etapa 18

(Igual à v2 — Arquitetura do slide, frame Instagram, validação, revisão, exportação Playwright, legenda, estrutura de pastas, entrega final, checklist.)

As únicas adições relevantes:

## Etapa 13 (Validação Antes do Preview) — adicionar:

- Todas as imagens geradas ou fornecidas estão em `imagens/`?
- Todas as imagens estão como `data:` URI base64 no HTML?
- Nenhuma imagem está com caminho absoluto ou relativo?
- O estilo visual das imagens está coerente entre slides?
- As imagens contêm texto que conflita com o copy do slide?
- O overlay (claro/escuro) garante legibilidade do texto sobre a imagem?

## Etapa 17 (Estrutura de Pastas) — adicionar `imagens/` à listagem:

```txt
carrossel-{slug}-{AAAA-MM-DD}/
  carousel.html
  imagens/                     ← NOVO na v3
    slide_01_source.png
    slide_03_source.png
    ...
  slides/
    slide_01.png
    slide_02.png
    ...
  legenda.txt
  metadata.json
```

## Etapa 17 — `metadata.json` ganha campo `imagens`:

```json
{
  "tema": "",
  ...
  "imagens": {
    "estrategia": "gerar" | "usuario" | "mista" | "tipografico",
    "gerador": "gpt-image-2",
    "estilo_visual": "photography | illustration | ...",
    "slides_com_imagem": [1, 3, 7]
  }
}
```

---

# Princípios de Design (v3)

(Igual à v2, com adições:)

- **Imagens geradas devem servir ao copy, não competir.** Negative space, overlay correto, e prompt sem texto/logo.
- **Coerência > qualidade individual.** 7 imagens lindas mas em estilos diferentes destroem o carrossel; 7 imagens medianas no mesmo estilo funcionam.
- **Tipografia puro é uma escolha válida.** Não force imagens onde a copy carrega o slide sozinho.
- **A cor da marca deve aparecer nas imagens geradas.** Injete `BRAND_PRIMARY` em palavras no prompt para garantir.
- **Imagens geradas são fonte open** — todas vão pra pasta `imagens/` versionada com o carrossel. Útil para revisão e para gerar variações depois.
