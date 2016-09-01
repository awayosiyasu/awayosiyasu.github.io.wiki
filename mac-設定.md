* brew update
  * 以下の様な、エラーが出てしまった
<pre>
$ brew update
error: The following untracked working tree files would be overwritten by merge:
    Library/Formula/autojump.rb
Please move or remove them before you can merge.
Updating 851e2e8..92144d4
Aborting
Error: Failed while executing git pull  origin 
    refs/heads/master:refs/remotes/origin/master
</pre>

* 対処
  * 以下の様なコマンドでリポジトリをgit resetすればいい。
<pre>
$ cd `brew --prefix`
$ git fetch origin
$ git reset --hard origin/master
</pre>