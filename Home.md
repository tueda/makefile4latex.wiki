## LaTeX with Japanese

Perhaps you want to change `TOOLCHAIN` such that PDF files are generated as `tex` -> `dvi` -> `pdf`:
```shell
echo 'TOOLCHAIN = platex_dvipdfmx' >.latex.mk
```
The default is `TOOLCHAIN = pdflatex`: it may be incompatible with documents prepared for pLaTeX.
If you need to typeset Japanese LaTeX documents with `pdflatex`,
see [this page](https://qiita.com/zr_tex8r/items/cdaac1500718eb9fa330).

Note that [arXiv](https://arxiv.org/) does *not* support `dvipdfmx`. This fact can easily cause troubles, for example, a wrong layout of graphics.

## KAKENHI LaTeX

To initialize a Git repository with [KAKENHI LaTeX](http://osksn2.hep.sci.osaka-u.ac.jp/%7Etaku/kakenhiLaTeX/), after downloading a zip file for your proposal, type the following commands (for example, with `kiban_c_utf_single_20180907.zip`):
```shell
unzip kiban_c_utf_single_20180907.zip
cd kiban_c_utf_single
wget https://raw.githubusercontent.com/tueda/makefile4latex/master/Makefile
echo 'TOOLCHAIN = platex_dvipdfmx' >.latex.mk
git init
make upgrade
make kiban_c.tar.gz
git add -f Makefile .latex.mk .gitignore $(tar tf kiban_c.tar.gz)
```
