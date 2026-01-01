# 勉強した手順を記録

## 初期のdirectory構成
workspaces/MY_CODESPACE_TEST

github側のdirectry名を修正の上、立ち上げ隅のcodespaceを立ち上げると、修正が反映されない。<br>
そのときはgit pushの上、workspaceを作成し直すと修正される。

## git init
- git initで初期化すると.gitが作成される。.gitに管理する情報が提示される。

## git commitまでの流れ、これでローカル側にcommitされる
README.mdはgithub側の機能で作った方が無難だが作ってみた<br>
1. VSCODE(Codespace)内の画面でREADME.md作成。
2. git statusで状態を確認<br>

**terminalでは以下が表示される**
```
@ymed1984 ➜ /workspaces/My_Codespace_Test (newbranch) $ git status
On branch newbranch
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```
3. git add README.mdでindex (Staging)を行う
   複数ファイルを修正したときは　git add --all
4. git commit -m "initial commmit"でstagingされたファイルをコミット

## git branchでブランチを作成
1. git branch <branch name>
2. git switch <branch name>
で作成可能。例えば<branch name>はnewbranchなどの適当な名前で。

## git mergeをしてみる
1. git switch main
```
@ymed1984 ➜ /workspaces/my_python_uv_codespace_setup (newbranch) $ git switch main 
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
```
2. git merge newbranch
```
@ymed1984 ➜ /workspaces/my_python_uv_codespace_setup (main) $ git merge newbranch 
Updating e15a288..4be5653
Fast-forward
 .gitignore      |  0
 README.md       |  8 +++-----
 study_github.md | 15 +++++++++------
 3 files changed, 12 insertions(+), 11 deletions(-)
 create mode 100644 .gitignore
```
でfast-forwardで展開可能。
fastforwardでしたくない場合は以下で実施。
1. git switch main
2. git merge --no-ff newbranch2

## git merge --squash <branch name>
これまでの修正をマージする

## remote repository
1. git fetch
2. git merge
これをgit pullと合わせていう。
- git push
情報をgithubのremote repositoryにをあげる。個人開発としてはこれで良い。

## 多人数開発の時の最低限のアプローチ
#### 以下手順で進める。位がわかれば良い。
1. publicなrepositoryを自分環境に移動 forkとよぶ。
2. forkしたrepositoryを以下で自分のlocal repositoryに入れる。
`git clone https://xxxx `
3. 同じように修正、staging、committしてローカルrepositoryにて
4. pushして自分の環境を
5. 修正インプットをする、これをpull requestと呼ぶ。│  
まあこの程度を理解しておけば、会話には参加できる。我々がこの作業をすることはあまりないかも。
