## Enabling SyncTeX

If you want to use an editor and a PDF viewer that support [SyncTeX](https://github.com/jlaurens/synctex):
```shell
echo 'LATEX_OPT += -synctex=1' >>.latex.mk
```


## LaTeX with Japanese

Perhaps you want to change `TOOLCHAIN` such that PDF files are generated as `tex` -> `dvi` -> `pdf`:
```shell
echo 'TOOLCHAIN = platex_dvipdfmx' >>.latex.mk
```
The default is `TOOLCHAIN = pdflatex`: it may be incompatible with documents prepared for pLaTeX.
If you need to typeset Japanese LaTeX documents with `pdflatex`,
see [this page (in Japanese)](https://qiita.com/zr_tex8r/items/cdaac1500718eb9fa330).

To embed all fonts into a PDF file, you probably also need to configure the system-wide font settings via `kanji-config-updmap-sys` or the `DVIPDF_OPT` variable per project, which is used for the command line options for `dvipdfmx`. See also [this page (in Japanese)](https://texwiki.texjp.org/?dvipdfmx%2F%E3%83%95%E3%82%A9%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%AD%E5%AE%9A) for `dvipdfmx` font settings. You might find the [`pdffonts`](http://manpages.ubuntu.com/manpages/bionic/man1/pdffonts.1.html) utility convenient to check if all fonts are correctly embedded.

Note that [arXiv](https://arxiv.org/) does *not* support `dvipdfmx`. This fact may cause troubles, for example, a wrong layout of graphics, when one does copy-and-paste and juggling some preamble of LaTeX documents and forgets to remove `dvipdfmx` option of packages.


## Embedding IPAex fonts

The following configuration in `.latex.mk` embeds IPAex fonts with TeX Live:
```make
TOOLCHAIN = platex_dvipdfmx
DVIPDF_OPT += -f ptex-ipaex.map
```
The next one is for upLaTeX:
```make
TOOLCHAIN = uplatex_dvipdfmx
DVIPDF_OPT += -f uptex-ipaex.map
```

## Embedding MS fonts on WSL/Cygwin

The following configuration in `.latex.mk` embeds MS Japanese fonts with TeX Live on WSL/Cygwin:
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
You may want to put the files to be cleaned (specified by `MOSTLYCLEANFILES`) into your `.gitignore`.


## KAKENHI LaTeX

To initialize a Git repository with [KAKENHI LaTeX (in Japanese)](http://osksn2.hep.sci.osaka-u.ac.jp/%7Etaku/kakenhiLaTeX/), after downloading a zip file for your proposal, type the following commands (for example, with `kiban_c_utf_single_20180907.zip`):
```shell
unzip kiban_c_utf_single_20180907.zip
cd kiban_c_utf_single
wget https://raw.githubusercontent.com/tueda/makefile4latex/master/Makefile
echo 'TOOLCHAIN = platex_dvipdfmx' >>.latex.mk
git init
make upgrade
make kiban_c.tar.gz
git add -f Makefile .latex.mk .gitignore $(tar tf kiban_c.tar.gz | sed '/\/$/d')
```

