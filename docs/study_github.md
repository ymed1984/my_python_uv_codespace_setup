# 勉強した手順を記載

## 初期のdirectory構成
workspaces/MY_CODESPACE_TEST

GitHub 側の directory 名を修正した後、既に起動済みの Codespace をそのまま使うと、修正が反映されない場合がある。<br>

その場合は以下の手順を取る。
1. 変更内容を git push する
2. Codespace を作り直す（新規 workspace を作成）
→ これで修正が反映される

## git init
- `git init` でリポジトリを初期化すると `.git` ディレクトリが作成される
- `.git` 以下に Git が管理する各種情報（HEAD, config, objects など）が格納される。<br>

## git commitまでの流れ、これでローカル側にcommitされる
※ README.md は GitHub 側の機能で作成する方が無難だが、今回は手動作成を試した。<br>

1. VS Code（Codespace）上で README.md を作成
2. `git status` で状態を確認

**terminalでは以下が表示される**
```
@ymed1984 ➜ /workspaces/My_Codespace_Test (newbranch) $ git status
On branch newbranch
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```
この状態は以下を意味する。
- まだ commit は一度も行われていない
- README.md は存在するが Git 管理下には入っていない（Untracked）

次のステップとして以下を行う。
```
git add README.md
git commit -m "add README"
```
これで README.md がローカルリポジトリに commit される。

## git branchでブランチを作成
1. git branch <branch name>
2. git switch <branch name>
で作成可能。例えば<branch name>はnewbranchなどの適当な名前で。
まとめて実施するなら`git switch -c <branch name>`でまとめて作成可能。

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
なんかしっくりこない。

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
