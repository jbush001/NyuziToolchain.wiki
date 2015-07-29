```bash
#!/bin/bash

git checkout upstream
rm -rf .clang-format .arcconfig *
svn co http://llvm.org/svn/llvm-project/llvm/trunk .
svn co http://llvm.org/svn/llvm-project/cfe/trunk tools/clang
svn co http://llvm.org/svn/llvm-project/lldb/trunk tools/lldb

git clone git@github.com:mclinker/mclinker.git tools/mclinker
rm -rf tools/mclinker/.git

#git checkout -- tools/mclinker

find . -type d -name .svn -exec rm -rf {} \;
find . -type f -name .gitignore -delete
git add --all .

#git commit -a -m "Pull latest code from upstream, SVN change #xxxxxx"
#git checkout master
#git checkout -b mergetemp
#git merge upstream
#git diff --name-only --diff-filter=U  # Show list of conflicts

#git diff -w --diff-filter=M upstream..master
```
