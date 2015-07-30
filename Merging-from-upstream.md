```bash
#!/bin/bash

git checkout upstream
rm -rf .clang-format .arcconfig *

SVNREV="$(svn info http://llvm.org/svn/llvm-project/llvm/trunk | grep Revision: | awk -F ' ' '{print $2}')"
svn co http://llvm.org/svn/llvm-project/llvm/trunk@$SVNREV .
svn co http://llvm.org/svn/llvm-project/cfe/trunk@$SVNREV tools/clang
svn co http://llvm.org/svn/llvm-project/lldb/trunk@$SVNREV tools/lldb
git clone git@github.com:mclinker/mclinker.git tools/mclinker
GITREV="$(cd tools/mclinker && git log -n 1 | grep commit | awk -F ' ' '{ print $2 }')"
rm -rf tools/mclinker/.git

#git checkout -- tools/mclinker

find . -type d -name .svn -exec rm -rf {} \;
find . -type f -name .gitignore -delete
git add --all .

git commit -a -m "Pull latest code from upstream llvm, lldb, cfe @$SVNREV, mclinker@$GITREV"
git checkout master
git checkout -b mergetemp
git merge upstream

# Show list of conflicts
git diff --name-only --diff-filter=U  

#git diff -w --diff-filter=M upstream..master
```
