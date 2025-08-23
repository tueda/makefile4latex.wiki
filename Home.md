## Downloading Makefile on demand

The main [`Makefile`](https://raw.githubusercontent.com/tueda/makefile4latex/master/Makefile) in this repository is all-in-one by design, but this means the file size is rather big. One may hesitate to put such a big file into a small project. There is an option: one can put a relatively small [`Makefile`](https://raw.githubusercontent.com/tueda/makefile4latex/master/get/Makefile), which downloads the main `Makefile` by `wget` or `curl` (cached for later use) and then builds documents.

```shell
curl -O https://raw.githubusercontent.com/tueda/makefile4latex/master/get/Makefile
```

By default, the main `Makefile` in the `master` branch will be downloaded and used. One can specify which revision should be used by setting `MAKEFILE4LATEX_REVISION ` in `latex.mk`:
```shell
echo 'MAKEFILE4LATEX_REVISION = ${revision}' >>latex.mk
```
where you should replace `${revision}` with a version number prefixed by `v` (i.e., one of the [available tags](https://github.com/tueda/makefile4latex/tags)), a branch name or any commit hash.

One can also specify the cache location for the downloaded `Makefile`, for example,
```shell
echo 'MAKEFILE4LATEX_CACHE = cache' >>latex.mk
```
sets the cache directory to the `cache` directory in the current directory. The default cache location is `$(HOME)/.cache/makefile4latex` on Linux and `$(HOME)/Library/Caches/makefile4latex` on macOS, respectively.


## Using this repository as a Git submodule

It is also possible to include this repository as a Git submodule:

```shell
git submodule add https://github.com/tueda/makefile4latex.git extern/makefile4latex
ln -s extern/makefile4latex/Makefile
ln -s extern/makefile4latex/.gitignore
git add Makefile .gitignore
```

To ensure that the submodule is up to date: 
```shell
git submodule update --init
```


## Cookiecutter template

```bash
cookiecutter gh:tueda/cookiecutter-latex-makefile
```


## Continuous Integration with GitHub Actions

```yaml
name: Build LaTeX document
on: [push]
jobs:
  build_latex:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - uses: xu-cheng/texlive-action/full@v1
      with:
        run: |
          apk add make
          make
    - uses: actions/upload-artifact@v1
      with:
        name: latex_artifact
        path: my_doc.pdf
```


## Continuous Integration with GitLab CI/CD

```yaml
image: texlive/texlive:latest

variables:
  MAKEFLAGS: COLOR=always
  MAKEFILE4LATEX_CACHE: cache

cache:
  key: ${CI_COMMIT_REF_SLUG}  # if you don't have any other caches and so you can share it across the same branch
  paths:
    - cache

lint:
  before_script:
    - apt-get update && apt-get install -y hunspell  # if you use Hunspell
  script:
    - make lint

typeset:
  script:
    - make
  artifacts:
    paths:
      - "*.pdf"
    exclude:
      - "*-converted-to.pdf"
    expire_in: 1 week

dist:
  script:
    - make dist
  artifacts:
    paths:
      - "*.tar.gz"
    expire_in: 1 week
```

## VSCode (LaTeX Workshop)

You can use `make`, instead of `latexmk`, within [Visual Studio Code LaTeX Workshop Extension](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) by adding items for [`latex-workshop.latex.recipes` and `latex-workshop.latex.tools`](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile#latex-recipes) in your `settings.json`:

```json
    "latex-workshop.latex.recipes": [
        {
            "name": "make 🔃",
            "tools": [
                "make"
            ]
        }
    ],    
    "latex-workshop.latex.tools": [
        {
            "name": "make",
            "command": "make",
            "args": [
                "-C",
                "%DIR%",
                "USE_LATEX_WORKSHOP=1",
                "%DOCFILE%.pdf"
            ]
        }
    ],
```

If you are somehow using VSCode in Windows (without the Remote-WSL extension) and still want to use TeX Live installed on WSL:
```json
    "latex-workshop.latex.tools": [
        {
            "name": "make",
            "command": "wsl.exe",
            "args": [
                "-e",
                "make",
                "USE_LATEX_WORKSHOP=1",
                "%DOCFILE%.pdf",
            ]
        }
    ],
```
You may also want to check the value of [`latex-workshop.latex.recipe.default`](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile#latex-workshoplatexrecipedefault).


## Window title for `make watch`

Put the following definitions into your `~/.latex.mk`.

1. GNU screen title:
```make
set_title = \
        case $$TERM in \
                screen*) \
                        printf '\033k'"$1"'\033\\';; \
        esac
```
2. tmux:
```make
set_title = \
        if [ -n "$$TMUX" ]; then \
                tmux rename-window "$1"; \
        fi
```


## Enabling SyncTeX

If you want to use an editor and a PDF viewer that support [SyncTeX](https://github.com/jlaurens/synctex):
```shell
echo 'LATEX_OPT += -synctex=1' >>latex.mk
```


## Using format files to speed up typesetting

Sometimes you may put too many things in the preamble of LaTeX documents, which slows down typesetting. This can happen for example when you use the [beamer](https://ctan.org/pkg/beamer) class with many [TikZ](https://ctan.org/pkg/pgf) libraries. One option to speed up typesetting is to [use format files](https://tex.stackexchange.com/a/28045). Suppose you have the following `mybeamer.tex`:
```latex
%&mybeamer
\documentclass{beamer}
\begin{document}
\begin{frame}
Your presentation here.
\end{frame}
\end{document}
```
The trick is `%&mybeamer` in the first line. This tells LaTeX to use `mybeamer.fmt` if exists. Now, with TeXLive, typing
```shell
make fmt
```
(or you can explicitly specify the target as `make mybeamer.fmt`) generates `mybeamer.fmt` from the preamble of `mybeamer.tex` with the help of [mylatexformat](https://ctan.org/pkg/mylatexformat). This is needed every time you modify anything in the preamble. If you have macros that may be often changed in the preamble, you can use the `\endofdump` command to stop dumping definitions into the format file, e.g.,
```latex
%&mybeamer
\documentclass{beamer}
\endofdump
\newcommand{\mycommand}{This definition is not dumped into the format file.}
\begin{document}
\begin{frame}
Your presentation here.
\mycommand
\end{frame}
\end{document}
```
Note that some LaTeX packages are incompatible with dumping in format files and you may need to load them after `\endofdump`.


## Externalizing TikZ graphics to speed up typesetting

You can use `\tikzexternalize` in the preamble in your LaTeX document
```tex
\usetikzlibrary{external}
\tikzexternalize[prefix=tikzcache/]
```
with the following configuration in `latex.mk`:
```make
LATEX_OPT += -shell-escape

PREREQUISITE += tikzcache

MOSTLYCLEANDIRS += tikzcache

tikzcache:
	mkdir -p tikzcache $(if $(BUILDDIR),$(BUILDDIR)/tikzcache)
```


## LaTeX with Japanese

Perhaps you want to change `TOOLCHAIN` such that PDF files are generated as `tex` -> `dvi` -> `pdf`:
```shell
echo 'TOOLCHAIN = platex_dvipdfmx' >>latex.mk
```
The default is `TOOLCHAIN = pdflatex`: it may be incompatible with documents prepared for pLaTeX.
If you need to typeset Japanese LaTeX documents with `pdflatex`,
see [this page (in Japanese)](https://qiita.com/zr_tex8r/items/cdaac1500718eb9fa330).

To embed all fonts into a PDF file, you probably also need to configure the system-wide font settings via `kanji-config-updmap-sys` or the `DVIPDF_OPT` variable per project, which is used for the command-line options for `dvipdfmx`. See also [this page (in Japanese)](https://texwiki.texjp.org/?dvipdfmx%2F%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%AD%E5%AE%9A) for `dvipdfmx` font settings. You might find the [`pdffonts`](http://manpages.ubuntu.com/manpages/bionic/man1/pdffonts.1.html) utility convenient to check if all fonts are correctly embedded.

Note that [arXiv](https://arxiv.org/) does *not* support `dvipdfmx`. This fact may cause troubles, for example, a wrong layout of graphics, when one does copy-and-paste and juggling some preamble of LaTeX documents and forgets to remove `dvipdfmx` option of packages.


## Embedding IPAex fonts

The following configuration in `latex.mk` embeds IPAex fonts with TeX Live:
```make
TOOLCHAIN = platex_dvipdfmx
DVIPDF_OPT += -f ptex-ipaex.map
```
The next one is for upLaTeX:
```make
TOOLCHAIN = uplatex_dvipdfmx
DVIPDF_OPT += -f uptex-ipaex.map
```

(Note: Another option would be to use the [PXchfon](https://ctan.org/pkg/pxchfon) package). 


## Embedding MS fonts on WSL/Cygwin

The following configuration in `latex.mk` embeds MS Japanese fonts with TeX Live on WSL/Cygwin:
```make
TOOLCHAIN = platex_dvipdfmx

# Use MS fonts if available.

ifeq ($(wildcard msfonts_tmp.map),)
$(shell echo 'rml    H   :0:msmincho_tmp.ttc'  >msfonts_tmp.map)
$(shell echo 'rmlv   V   :0:msmincho_tmp.ttc' >>msfonts_tmp.map)
$(shell echo 'gbm    H   :0:msgothic_tmp.ttc' >>msfonts_tmp.map)
$(shell echo 'gbmv   V   :0:msgothic_tmp.ttc' >>msfonts_tmp.map)
endif

ifeq ($(wildcard msmincho_tmp.ttc),)
ifneq ($(wildcard /mnt/c/Windows/Fonts/msmincho.ttc),)
$(shell ln -s /mnt/c/Windows/Fonts/msmincho.ttc msmincho_tmp.ttc)
else
ifneq ($(wildcard /cygdrive/c/Windows/Fonts/msmincho.ttc),)
$(shell ln -s /cygdrive/c/Windows/Fonts/msmincho.ttc msmincho_tmp.ttc)
endif
endif
endif

ifeq ($(wildcard msgothic_tmp.ttc),)
ifneq ($(wildcard /mnt/c/Windows/Fonts/msgothic.ttc),)
$(shell ln -s /mnt/c/Windows/Fonts/msgothic.ttc msgothic_tmp.ttc)
else
ifneq ($(wildcard /cygdrive/c/Windows/Fonts/msgothic.ttc),)
$(shell ln -s /cygdrive/c/Windows/Fonts/msgothic.ttc msgothic_tmp.ttc)
endif
endif
endif

ifneq ($(and $(wildcard msfonts_tmp.map),$(wildcard msmincho_tmp.ttc),$(wildcard msgothic_tmp.ttc)),)
DVIPDF_OPT += -f msfonts_tmp.map
endif
```


## KAKENHI LaTeX

A [cookiecutter template](https://github.com/tueda/cookiecutter-kakenhi-latex-makefile) is available.

<!--
To initialize a Git repository with [KAKENHI LaTeX (in Japanese)](http://osksn2.hep.sci.osaka-u.ac.jp/%7Etaku/kakenhiLaTeX/), after downloading a zip file for your proposal, type the following commands (for example, with `kiban_c_utf_single_20180907.zip`):
```shell
unzip kiban_c_utf_single_20180907.zip
cd kiban_c_utf_single
# Initialize the repository.
git init
curl -O https://raw.githubusercontent.com/tueda/makefile4latex/master/get/Makefile
make upgrade  # downloads .gitignore
echo 'TOOLCHAIN = platex_dvipdfmx' >latex.mk
# Find dependencies of the main file.
NAME=kiban_c
sed 's/.*demonstration/%&/' $NAME.tex >$NAME.tex.tmp; mv $NAME.tex.tmp $NAME.tex  # comments \input{jack_pub} out
make $NAME.tar.gz  # contains only required files.
git add -f Makefile latex.mk .gitignore $(tar tf $NAME.tar.gz | sed '/\/$/d')
```
-->