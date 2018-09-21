## KAKENHI LaTeX

To initialize a repo with [KAKENHI LaTeX](http://osksn2.hep.sci.osaka-u.ac.jp/%7Etaku/kakenhiLaTeX/), after downloading a zip file for your proposal, type the following commands, for example:
```
unzip kiban_c_utf_single_20180907.zip
cd kiban_c_utf_single
wget https://raw.githubusercontent.com/tueda/makefile4latex/master/Makefile
echo 'TOOLCHAIN = platex_dvipdfmx' >.latex.mk
git init
make upgrade
make kiban_c.tar.gz
git add -f Makefile .latex.mk .gitignore $(tar tf kiban_c.tar.gz)
```

