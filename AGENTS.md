# Instruções para agentes

Repositório da disciplina "Programação aplicada à Engenharia Cartográfica". O conteúdo é escrito em português (pt-BR).

## Estrutura

- `README.md`: lista das aulas na ordem do curso, com links para os PDFs em `aulas/`. Ao criar ou renomear uma aula, atualize o link. Aulas prontas levam `(ok)`; as incompletas, `(Iniciado)` ou `(Em trabalho)`.
- `aulas/*.pdf`: slides compilados, versionados no git (são o que os alunos abrem pelo GitHub).
- `aulas/modelo_latex/`: fontes LaTeX (Beamer) das aulas.
- `aulas/jupyter/`: cadernos dos laboratórios (abertos pelo Google Colab).
- `projeto_*`: enunciados e código dos projetos.

## Slides em LaTeX

### Arquivos

- Uma aula por arquivo: `aulas/modelo_latex/<nome>.tex`, com `<nome>` em snake_case sem acentos (ex.: `servicos_web_geograficos.tex`). O PDF final tem o mesmo nome.
- Figuras da aula em `aulas/modelo_latex/<nome>_figs/`, com nomes descritivos (ex.: `qgis_menu_wms.png`), nunca os nomes gerados por LibreOffice/PowerPoint.
- Comece pelo `aula_modelo.tex`. Todo arquivo segue o esqueleto:

```latex
\documentclass{beamer}
\usepackage{aula}            % [english] para aulas em inglês
\title{...}
\date{\today}
\begin{document}
\input{capa}
\sumario
\section{...}
...
\end{document}
```

### Estilo (`aula.sty`)

- Não altere `aula.sty` para uma aula só; pacotes e bibliotecas TikZ extras vão no preâmbulo da própria aula (ex.: `\usepackage{xurl}`, `\usetikzlibrary{fit,backgrounds}`).
- `\section` e `\subsection` geram automaticamente um slide de sumário; não crie esses slides à mão.
- Use os comandos do estilo: `\colimage{arquivo}` para imagens em colunas, `\espaco` para espaçamento vertical, ambiente `exemplo` para blocos de exemplo.
- Código em `minted` (`\begin{minted}{python}`), com o frame marcado `[fragile]`.
- **Diagramas são desenhados em TikZ**, não colados como imagem, usando os estilos comuns: `caixa=<Cor>`, `camada`, `seta=<Cor>`, `rotulo`, `nota`, `geo`, `ponto`, `neuronio` e `\passo{n}`, com as cores `CorAzul`, `CorLaranja`, `CorVerde`, `CorVermelho`, `CorRoxo`, `CorCinza`, `CorAmarelo` (e os apelidos `CorCliente`, `CorServidor`, `CorBanco`). Ícones e logotipos dos originais viram caixas com texto.
- Capturas de tela continuam como imagens.

### Armadilhas conhecidas

- Estilos TikZ com parâmetro (`meuestilo/.style={caixa=#1}`) não podem ser definidos dentro de `\newcommand` nem dentro de um frame não `fragile`: o `#1` é confundido com o argumento da macro/frame. Defina-os com `\tikzset{...}` no preâmbulo.
- URLs com `%` ou `#` exigem frame `[fragile]`. URLs longas: carregue `xurl` e use `\url{...}` (ou `\href{url}{texto}`).
- Diagramas largos: envolva o `tikzpicture` em `\resizebox{\textwidth}{!}{...}`.

### Compilação e verificação

```bash
cd aulas/modelo_latex
pdflatex -shell-escape -synctex=1 -interaction=nonstopmode -output-directory=build <nome>.tex   # rode duas vezes
grep -nE "^!|Overfull" build/<nome>.log
```

- `-shell-escape` é obrigatório por causa do `minted`. `build/` é ignorado pelo git.
- Corrija todo erro (`!`) e todo `Overfull \vbox` (conteúdo saindo do slide).
- Renderize as páginas (`pdftoppm -r 60 -png build/<nome>.pdf <pasta>/p`) e olhe os slides, principalmente os diagramas: sobreposição de texto e caixas não aparece no log.
- Depois mova o PDF para `aulas/` (`python move_pdfs.py` move todos os PDFs de `build/`) e confira o link no `README.md`.

## Converter uma aula de ODP/PPTX para LaTeX

1. O editável fica em `aulas/modelo_latex/` e o PDF antigo em `aulas/`.
2. Extraia o texto dos slides lendo o `content.xml` de dentro do `.odp` (é um zip) e as imagens de `Pictures/`.
3. Renderize o PDF antigo para ver o layout de cada slide e identificar quais imagens são diagramas (refazer em TikZ) e quais são capturas de tela (copiar para `<nome>_figs/`).
4. Preserve o conteúdo; slides muito densos podem ser divididos em dois. Use o sumário do original para definir `\section`/`\subsection`.
5. Compile, verifique como acima, mova o PDF, atualize o `README.md` e remova o PDF antigo se o nome mudou.
