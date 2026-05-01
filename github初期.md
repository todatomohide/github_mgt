# github 初期設定
git config --global user.name "github user"
git config --user.gmail github@example.com

git init

git add .

github →　new repository →　URL https://github.com/todatomohide/github_mgt.git

## 画面の下に下記のコマンドが表示される
## 新規リポジトリ
create a new repository on the command line
echo "# github_mgt" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/todatomohide/github_mgt.git
git push -u origin main

##　すでにローカルリポジトリが存在する場合
 push an existing repository from the command line
git remote add origin https://github.com/todatomohide/github_mgt.git
git branch -M main
git push -u origin main


## 実行ログ

PS C:\> git remote add origin https://github.com/todatomohide/github_mgt.git
PS C:\> git branch -M main                                                  
PS C:\> git push -u origin main
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 259 bytes | 259.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/todatomohide/github_mgt.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

