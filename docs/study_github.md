# Git, Github勉強メモ
## 一連の作業のイメージ

**基本的には修正不要ならgit clone後に環境を使えば良い。修正をする前提の説明をしてます。**

### 同じグループのRemote Repositoryからの修正作業の場合。
1. `git clone <URL>`で自分のローカルRepository展開。
2. `git add xxx` `git commit -m "text"` `git switch main` `git merge <Branchname>`で修正。
3. 修正が必要なら、`git push`でRemote Repository側へ修正展開。

### 他グループのPublicなRemote Repositoryからの修正作業の場合。
**修正不要ならgit clone後に環境を使えば良い**
1. githubのウェブサイトから、publicな環境をforkして自分のGithubへ。
2. `git clone <URL>`で自分のローカルRepository展開
3. `git add xxx` `git commit -m "text"` `git switch main` `git merge <Branchname>`で修正。
4. 修正が必要なら、`git push`でRemote Repository側へ修正展開。
5. (元のRepositoryの修正をする場合)Pull Requestして修正を反映依頼する

## ここから作業説明
### 初期のdirectory構成
workspaces/my_python_uv_codespace_setup

GitHub 側の directory 名を修正した後、既に起動済みの Codespace をそのまま使うと、修正が反映されない場合がある。<br>

その場合は以下の手順を取る。
1. 変更内容を `git push` してgithub側に修正を更新
2. Codespace を削除して再起動（新規 workspace を作成）
→ これで修正が反映される

### git init
`git init` でリポジトリを初期化すると `.git` ディレクトリが作成される。
`.git` 以下に Git が管理する各種情報（HEAD, config, objects など）が格納される。<br>

### ローカルリポジトリへgit commitまで行う
※ README.md は GitHub 側の機能で作成する方が無難だが、今回は手動作成を試した。<br>

1. VS Code（Codespace）上で README.md を作成
2. `git status` で状態を確認。terminal上では以下が表示
```sh
@ymed1984 ➜ /workspaces/My_Codespace_Test (newbranch) $ git status
On branch newbranch
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```
この状態は以下を意味する。
- まだ commit は一度も行われていない
- README.md は存在するが Git 管理下には入っていない（Untrackedの状態)

次のステップとして以下を行う。

3. `git add README.md`にてStagingする。このときにはまだindex側に記載された状態。ここでStagingをやめたい場合は、`git restore --staged <filen ame>`で対応可能。

4. `git commit -m "add README"`
これで README.md がローカルリポジトリに commitされる。

### git branchでブランチを作成
1. `git branch <branch name>`でブランチを作成。
2. `git switch <branch name>`
で作成したブランチに移動する。
まとめて実施するなら`git switch -c <branch name>`でまとめて作成->移動が可能。

### git merge
1. `git switch main`で修正したブランチからmainブランチへ。
```sh
@ymed1984 ➜ /workspaces/my_python_uv_codespace_setup (newbranch) $ git switch main 
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
```
2. `git merge newbranch`でmainからnewbranchをmergeする。
```sh
@ymed1984 ➜ /workspaces/my_python_uv_codespace_setup (main) $ git merge newbranch 
Updating e15a288..4be5653
Fast-forward
 .gitignore      |  0
 README.md       |  8 +++-----
 study_github.md | 15 +++++++++------
 3 files changed, 12 insertions(+), 11 deletions(-)
 create mode 100644 .gitignore
```

fastforwardでしたくない場合は以下で実施。
1. `git switch main`
2. `git merge --no-ff newbranch`
なんかしっくりこないけど仕方ない。

### mainでなくてBranchで対応したいのにmainで修正したのを修正したい
1. `git stash`で修正内容を退避させる
2.  branch作成手順で新しいブランチを作成
3. `git stash pop`で修正内容を反映
4. あとは同じ流れで修正する

`git merge --squash <branch name>`
これまでの複数回commitした内容を忘れてmergeする。fastforwardのみ。

### Remote repositoryへ修正した内容をpush
1. `git push`でcommitした内容をRemote Repositoryへ合わせる

### Github上のデータが修正されているケースもある。
1. `git fetch` で最新情報を合わせる。
2. `git merge` で自分の環境とmergeする。
これを`git pull`と合わせていう。


## 多人数開発の時の最低限のアプローチ
#### 以下手順で進める。位がわかれば良い。
1. publicなrepositoryを自分環境に移動 forkと呼ぶ。forkした環境は自分のRemote Repositoryに保管されるのでいじって良苦なる。
2. forkしたrepositoryを以下で自分のlocal repositoryに入れる。
`git clone https://xxxx `
3. 上記と同じように修正、staging、commitしてローカルrepositoryにて作業完了。
4. pushして自分のforkしたRemote Repositoryへ反映させる。
5. 修正を元の作成者に連絡して、修正を反映依頼する。これをpull requestと呼ぶ。│  
