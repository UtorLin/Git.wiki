# 設定使用者名稱及信箱

$git config --global use.name "{{Type User Name}}"

$git config --global use.email "{{Type User Email}}"

$git config --global --list  ##查看設定內容

$vi ~/.gitconfig ##使用Vi編輯global config

$git init ##initialize git


# Clone Git Res

$git clone {{url}} 

# Git 提交更改

$git add {{file name}} ##加入至staging area

$git status ##檢視git目錄狀況
(git status 預設為--long -s比較清楚)

$git rm --cached {{file name}} ##收回staging area的內容

$git commit -m "{{message}}" ##提交至git directory，必須加提交訊息

# Git Log

$git log ##顯示歷史紀錄

$git log --oneline ##顯示歷史紀錄並將每條歷史紀錄縮為單行

$git log {{file name}} ##顯示該檔案的歷史紀錄

$git log {{since ID}}..{{until ID}} ##顯示Since Id ~~ until Id之間的提交

$git log -n {{limit}} ##顯示limte筆提交

# Git Checkout

該指令可以使Head指向某一分支 ex.

$git checkout {{Branch-Name}}

亦可使Head指向某一commit

$git checkout {{commit Id}}


