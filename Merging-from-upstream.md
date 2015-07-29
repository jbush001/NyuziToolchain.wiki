```bash
#!/bin/bash

git checkout upstream
rm -rf .clang-format .arcconfig *

REVISION="$(svn info http://llvm.org/svn/llvm-project/llvm/trunk | grep Revision: | awk -F ' ' '{print $2}')"
svn co http://llvm.org/svn/llvm-project/llvm/trunk@$REVISION .
svn co http://llvm.org/svn/llvm-project/cfe/trunk@$REVISION tools/clang
svn co http://llvm.org/svn/llvm-project/lldb/trunk@$REVISION tools/lldb

git clone git@github.com:mclinker/mclinker.git tools/mclinker
rm -rf tools/mclinker/.git

#git checkout -- tools/mclinker

find . -type d -name .svn -exec rm -rf {} \;
find . -type f -name .gitignore -delete
git add --all .

git commit -a -m "Pull latest code from upstream, SVN change #$REVISION"
git checkout master
git checkout -b mergetemp
git merge upstream

# Show list of conflicts
git diff --name-only --diff-filter=U  

#git diff -w --diff-filter=M upstream..master
```
