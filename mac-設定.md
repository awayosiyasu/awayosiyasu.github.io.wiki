* http://blog.f13.jp/post/20626146392/brew%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88brew-update%E3%81%AB%E5%A4%B1%E6%95%97%E3%81%97%E3%81%A6%E3%81%97%E3%81%BE%E3%81%A3%E3%81%9F%E3%81%AE%E3%81%A7%E5%AF%BE%E5%87%A6%E3%81%99%E3%82%8B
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