# Matemática

Notas de aula da minha graduação em Matemática na [UFMT][0], que concluí em 2010, escritas em [LaTeX][1].

O objetivo é compartilhar o conhecimento. Aqui você encontra os PDFs e também os arquivos `.tex` e as imagens usados para gerá-los.

> O material é preliminar e está sujeito a conter erros. Sugestões e críticas são bem-vindas: abra uma [issue][2].

## Disciplinas

Clique na capa para abrir o PDF.

| | | |
|:---:|:---:|:---:|
| [<img src="img/algebra_linear.jpg" width="220" alt="Capa de Álgebra Linear">](algebra_linear_original.pdf) | [<img src="img/analise.jpg" width="220" alt="Capa de Análise">](analise_original.pdf) | [<img src="img/calculo3.jpg" width="220" alt="Capa de Cálculo 3">](calculo3_original.pdf) |
| **Álgebra Linear**<br>312 páginas<br>[PDF](algebra_linear_original.pdf) · [LaTeX](algebra_linear) | **Análise**<br>217 páginas<br>[PDF](analise_original.pdf) · [LaTeX](analise) | **Cálculo 3**<br>121 páginas<br>[PDF](calculo3_original.pdf) · [LaTeX](calculo3) |
| [<img src="img/graphics_experience.jpg" width="220" alt="Capa de Graphics Experience">](graphics_experience_original.pdf) | [<img src="img/pe.jpg" width="220" alt="Capa de Probabilidade e Estatística">](pe_original.pdf) | [<img src="img/topologia.jpg" width="220" alt="Capa de Topologia">](topologia_original.pdf) |
| **Graphics Experience**<br>241 páginas<br>[PDF](graphics_experience_original.pdf) · [LaTeX](graphics_experience) | **Probabilidade e Estatística**<br>57 páginas<br>[PDF](pe_original.pdf) · [LaTeX](pe) | **Topologia**<br>123 páginas<br>[PDF](topologia_original.pdf) · [LaTeX](topologia) |
| [<img src="img/vc.jpg" width="220" alt="Capa de Variáveis Complexas">](vc_original.pdf) | | |
| **Variáveis Complexas**<br>58 páginas<br>[PDF](vc_original.pdf) · [LaTeX](vc) | | |

## Arquivos LaTeX

Compile a partir da pasta do arquivo principal, pois os caminhos das figuras são relativos a ela.

| Disciplina | Arquivo principal | Compilador |
|---|---|---|
| Álgebra Linear | [`algebra_linear/final11/algebra_linear_3ed_Final11.tex`](algebra_linear/final11/algebra_linear_3ed_Final11.tex) | `latex` + `dvips` |
| Análise | [`analise/final12/analise_2ed_final12.tex`](analise/final12/analise_2ed_final12.tex) | `pdflatex` |
| Cálculo 3 | [`calculo3/Cad_Calculo3_2010_2ed.tex`](calculo3/Cad_Calculo3_2010_2ed.tex) | `latex` + `dvips` |
| Graphics Experience | [`graphics_experience/Graphics_Experience_Final2009.tex`](graphics_experience/Graphics_Experience_Final2009.tex) | `latex` + `dvips` |
| Probabilidade e Estatística | [`pe/PE.tex`](pe/PE.tex) | `pdflatex` |
| Topologia | [`topologia/Topologia_Final11.tex`](topologia/Topologia_Final11.tex) | `pdflatex` |
| Variáveis Complexas | [`vc/vc_2009.tex`](vc/vc_2009.tex) | `pdflatex` |

Os arquivos são de 2009 a 2012 e foram convertidos para UTF-8. Como são antigos, podem precisar de ajustes nas distribuições atuais do LaTeX.

## Como usar o LaTeX

Você pode compilar os arquivos direto no navegador ou instalar o LaTeX no seu computador.

### Online, sem instalar nada

| Site | Indicado para |
|---|---|
| [Overleaf](https://www.overleaf.com/) | A opção mais conhecida, boa para começar. Aceita projetos completos em `.zip`. |
| [Papeeria](https://papeeria.com/) | Alternativa ao Overleaf, com edição colaborativa. |
| [CoCalc](https://cocalc.com/features/latex-editor) | Quem também quer usar Jupyter, Python ou SageMath. |
| [TeXLive.net](https://texlive.net/run) | Testar trechos curtos, sem criar conta. Não serve para os livros completos. |

Para abrir uma disciplina no Overleaf:

1. Nesta página do GitHub, clique em **Code > Download ZIP** e extraia o arquivo.
2. Compacte em `.zip` somente a pasta da disciplina, por exemplo `vc`.
3. No Overleaf, crie um projeto novo com a opção de enviar um projeto (*Upload project*) e escolha esse `.zip`.
4. Nas configurações do projeto, selecione o arquivo principal (*Main document*) e o compilador (*Compiler*) conforme a tabela acima. Para `latex` + `dvips`, escolha **LaTeX**.
5. Clique em **Recompile**.

O plano gratuito limita o tempo de compilação, e os livros maiores podem ultrapassá-lo. Nesse caso, instale o LaTeX no computador.

### Linux

A instalação completa ocupa vários gigabytes, mas já traz todos os pacotes.

```bash
# Debian, Ubuntu e derivados
sudo apt update
sudo apt install texlive-full

# Fedora
sudo dnf install texlive-scheme-full

# Arch Linux
sudo pacman -S texlive texlive-langportuguese
```

### Windows

1. Na [página do TeX Live para Windows](https://tug.org/texlive/windows.html), baixe e execute o `install-tl-windows.exe`.
2. Siga o assistente com as opções padrão. O download é grande e pode demorar.
3. Abra um novo Prompt de Comando para usar os comandos abaixo.

O TeX Live já inclui o editor TeXworks. Uma alternativa menor é o [MiKTeX](https://miktex.org/download), que baixa os pacotes conforme o uso, mas nele o `latexmk` exige instalar o Perl à parte.

### macOS

Com o [Homebrew](https://brew.sh/):

```bash
brew install --cask mactex-no-gui
```

Sem o Homebrew, baixe o instalador do [MacTeX](https://tug.org/mactex/), que inclui o editor TeXShop. Depois de instalar, abra um novo terminal.

### Compilando no computador

Confira a instalação com `latexmk --version`. Depois, entre na pasta do arquivo principal e rode o comando correspondente ao compilador da tabela:

```bash
git clone https://github.com/rg3915/matematica.git

# pdflatex
cd matematica/vc
latexmk -pdf vc_2009.tex

# latex + dvips
cd ../calculo3
latexmk -pdfps Cad_Calculo3_2010_2ed.tex
```

O `latexmk` repete a compilação quantas vezes for preciso para montar o sumário, o índice e as referências. Para apagar os arquivos auxiliares, use `latexmk -c`.

Se preferir um editor, o [VS Code](https://code.visualstudio.com/) com a extensão [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) funciona nos três sistemas.

## Licença

Este material é licenciado pela [Creative Commons Atribuição-NãoComercial-CompartilhaIgual 4.0 Internacional][10] (CC BY-NC-SA 4.0). Você pode copiar, compartilhar e adaptar o conteúdo, desde que indique a autoria, não o use para fins comerciais e distribua as adaptações sob a mesma licença.

[0]: https://www.ufmt.br/
[1]: https://www.latex-project.org/
[2]: https://github.com/rg3915/matematica/issues
[10]: https://creativecommons.org/licenses/by-nc-sa/4.0/deed.pt-br
