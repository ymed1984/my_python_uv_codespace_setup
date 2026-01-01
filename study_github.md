# 勉強した手順を記録

## 初期のdirectory構成
workspaces/MY_CODESPACE_TEST

## git init
- git initで初期化すると.gitが作成される。.gitに管理する情報が提示される

## git commitまでの流れ、これでローカル側にcommitされる
README.mdはgithub側の機能で作った方が無難だが作ってみた<br>
1. VSCODE(Codespace)内の画面でREADME.md作成
2. git statusで状態を確認<br>

terminal
```
@ymed1984 ➜ /workspaces/My_Codespace_Test (newbranch) $ git status
On branch newbranch
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md
```
3. git add README.mdでindex (Staging)を行う
4. git commit -m "initial commmit"でstagingされたファイルをコミット

## git branchでブランチを作成
1. git branch <branch name>
2. git switch <branch name>
で作成可能

## git mergeをしてみる
1. git switch main 
2. git merge newbranch
でfast-forwardで展開可能。
fastforwardでしたくない場合は

1. git switch main
2. git merge --no-ff newbranch2