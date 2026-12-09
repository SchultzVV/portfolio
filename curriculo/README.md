# Currículo — fontes LaTeX

Fontes `.tex` e PDFs compilados do currículo. Estrutura preservada como estava
na máquina local (`~/Documents/curriculos`), sem reorganização.

## Qual arquivo é o atual

**`tex/last.tex`** → compila em **`tex/last.pdf`** (29/09/2026).

É a versão mais recente: inclui ABC Technology/Find4You (Client: TOTVS),
o resumo reescrito ("building production ML systems since 2021") e metadados
de PDF (`pdftitle`/`pdfauthor`/`pdfsubject`).

## Linhagem das versões

| Data | Arquivo | O que mudou |
|---|---|---|
| 03/08/2026 | `new/newme(2026-08-03).tex` | base; TOTVS e CWI (Client: Xertica) como "Presente", texto em PT/EN misturado |
| 29/09/2026 | `last/old/last_2026-09-29_antes-foodchain.tex` | CWI expandida com 5 bullets (CLM, RAG, Agentic RAG com LlamaIndex/pgvector/Bedrock) |
| 29/09/2026 | **`tex/last.tex`** ← **atual** | ABC Technology/Find4You separada da CWI; CWI reduzida a 2 bullets; GATEWARE ganha bullet de Azure/150 usuários; dissertação no Education |

## Pastas

| Caminho | Conteúdo |
|---|---|
| `tex/last.tex`, `tex/last.pdf` | versão atual |
| `tex/Vitor_Vaz_Schultz_Senior_ML_Engineer/` | classe `.cls`, fontes Lato/Raleway e variantes do CV |
| `last/` | último PDF gerado + `last/old/` com versões anteriores |
| `new/` | snapshot de 03/08/2026 |

### Variantes em `tex/Vitor_Vaz_Schultz_Senior_ML_Engineer/`

| Arquivo | Para quê |
|---|---|
| `me_brasileiro.tex` | versão PT-BR |
| `me_agentic_copilot.tex` | versão enxuta com foco em agentes/copilot |
| `allme.tex` | versão longa (histórico completo) |
| `me.tex`, `newme(last).tex` | iterações intermediárias |
| `deedy_resume-reversed.tex` | template Deedy original (referência, não é o CV) |
| `deedy_resume-reversed-claudio.tex` | adaptação para terceiro |
| `deedy-resume-reversed.cls` | **classe LaTeX — necessária para compilar** |
| `fonts/` | Lato (.ttf) e Raleway (.otf) — **necessárias, a classe as carrega via fontspec** |
| `publications.bib` | referências bibliográficas |

## Compilar

Precisa de **XeLaTeX** (a classe usa `fontspec`; não compila com `pdflatex`).

```bash
make           # compila tex/last.tex -> tex/last.pdf
make clean     # remove auxiliares
```

Ou manualmente, de dentro de `tex/`:

```bash
xelatex -output-directory=. last.tex
```

> O `.tex` espera `deedy-resume-reversed.cls` e `fonts/` no mesmo diretório — o
> Makefile resolve isso via `TEXINPUTS`.

## Duplicatas conhecidas

Mantidas de propósito (cópias byte a byte, ~46 KB cada):

- `tex/last.tex` ≡ `tex/last_foodchain.tex`
- `tex/last.pdf` ≡ `tex/last_foodchain.pdf` ≡ `last/Vitor_Vaz_Schultz_Senior_ML_Engineer_last.pdf`
- `tex/Vitor_Vaz_Schultz_Senior_ML_Engineer/newme(last).tex` ≡ `last/old/newme(last).tex`

## Pendências no conteúdo

- `tex/last.tex:76` tem um comentário interno `% TODO(Vitor): ...` sobre cadastro
  de regras pelo gestor.
- Datas sobrepostas: CWI Software como `Mar 2026 – Present` e
  ABC Technology/Find4You como `Jun 2026 – Oct 2026` ao mesmo tempo.

## Relacionado

Material de estudo e projetos próprios: [`SchultzVV/HISTORY`](https://github.com/SchultzVV/HISTORY)
(repo próprio, sincronizado — não duplicado aqui).
