- Clone a new work directory
<pre>
git clone git@github.com:jbush001/LLVM-GPGPU.git llvm_merge
cd llvm_merge
</pre>

- Switch to upstream branch
<pre>
git checkout upstream
</pre>

- Obliterate existing code and sync SVN repositories over the top of it. Remember the revision number
<pre>
rm -rf .clang-format .arcconfig *
svn co http://llvm.org/svn/llvm-project/llvm/trunk .
svn co http://llvm.org/svn/llvm-project/cfe/trunk tools/clang
git clone https://code.google.com/p/mclinker/ tools/mclinker
</pre>

- Remove SVN and GIT boogers
<pre>
rm -rf tools/mclinker/.git
find . -type d -name .svn -exec rm -rf {} \;
find . -type f -name .gitignore -delete
</pre>

- Check it in 
<pre>
git add --all .
git commit -a -m "Pull latest code from upstream, SVN change #xxxxxx"
</pre>

- Switch back to master and merge
<pre>
git checkout master
git merge upstream
git diff --name-only --diff-filter=U  # Show list of conflicts
</pre>
