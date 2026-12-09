# Currículo — fontes LaTeX

Fontes `.tex` e PDFs compilados do currículo. Estrutura preservada como estava
na máquina local (`~/Documents/curriculos`), sem reorganização.

## Qual arquivo é o atual

Há duas versões atuais, ambas de 09/12/2026:

| Arquivo | Foco |
|---|---|
| **`tex/last.tex`** → **`tex/last.pdf`** | principal, engenharia de ML/software (GenAI, LLMOps, MLOps). É o PDF para o qual os READMEs do portfólio apontam. CWI Software como primeira experiência, com o bullet de infraestrutura em Kubernetes (AKS). |
| **`tex/last_quantum_information.tex`** → **`tex/last_quantum_information.pdf`** | variante Quantum ML: título com "M.Sc. in Quantum Information Theory", resumo em torno da dissertação, Education em largura total antes das experiências, linha "Quantum Computing" nas skills e PyTorch explícito. |

> ⚠️ Os dois PDFs de 09/12/2026 **não saíram do XeLaTeX**: a máquina não tinha
> TeX instalado, então foram renderizados pelo Chrome headless a partir de um
> espelho HTML do conteúdo de cada `.tex` (mesma fonte Lato, 1 página). Os dois
> `.tex` ainda **não foram compilados** — ao rodar `make`, conferir se continuam
> cabendo em 1 página e ajustar espaçamento se precisar.

## Linhagem das versões

| Data | Arquivo | O que mudou |
|---|---|---|
| 03/08/2026 | `new/newme(2026-08-03).tex` | base; TOTVS e CWI (Client: Xertica) como "Presente", texto em PT/EN misturado |
| 29/09/2026 | `last/old/last_2026-09-29_antes-foodchain.tex` | CWI expandida com 5 bullets (CLM, RAG, Agentic RAG com LlamaIndex/pgvector/Bedrock) |
| 29/09/2026 | `tex/last_foodchain.tex` | ABC Technology/Find4You separada da CWI; CWI reduzida a 2 bullets; GATEWARE ganha bullet de Azure/150 usuários; dissertação no Education |
| 09/12/2026 | **`tex/last_quantum_information.tex`** ← **atual (variante quantum)** | foco Quantum ML: título com M.Sc., resumo novo, Education em destaque, skills de quântica + PyTorch, linhas de skills consolidadas, CWI primeiro |
| 09/12/2026 | **`tex/last.tex`** ← **atual (principal)** | parte do `last_foodchain.tex`: CWI Software primeiro, bullet de Kubernetes (AKS) na CWI, Kubernetes no resumo e nas skills |

## Pastas

| Caminho | Conteúdo |
|---|---|
| `tex/last.tex`, `tex/last.pdf` | versão atual (principal) |
| `tex/last_quantum_information.tex`, `.pdf` | versão atual (variante Quantum ML) |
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
make MAIN=last_quantum_information   # compila a variante Quantum ML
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

- `tex/last.pdf` ≡ `last/Vitor_Vaz_Schultz_Senior_ML_Engineer_last.pdf` (cópia com nome bom para anexar)
- `tex/last_foodchain.tex` / `.pdf` deixaram de ser cópia do `last` em 09/12/2026: são a versão de 29/09/2026
- `tex/Vitor_Vaz_Schultz_Senior_ML_Engineer/newme(last).tex` ≡ `last/old/newme(last).tex`

## Pendências no conteúdo

- `tex/last.tex` (bloco ABC Technology) tem um comentário interno `% TODO(Vitor): ...` sobre cadastro
  de regras pelo gestor.
- Datas sobrepostas: CWI Software como `Mar 2026 – Present` e
  ABC Technology/Find4You como `Jun 2026 – Oct 2026` ao mesmo tempo.

## Relacionado

Material de estudo e projetos próprios: [`SchultzVV/HISTORY`](https://github.com/SchultzVV/HISTORY)
(repo próprio, sincronizado — não duplicado aqui).
