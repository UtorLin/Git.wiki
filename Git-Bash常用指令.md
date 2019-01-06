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

$git commit -am "{{message}}" ##提交至git directory，且先做掉add部分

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

#### Head 指的是指向某一分支的指標，可當作 Head 是指現在處在哪一個分支 ####
#### detached HEAD指斷頭，就是Head目前在某一個commit，而該commit並沒有任何一個分支指向他，此時若跳去其他的branch，則Head在此處做的任何修改都將消失，但可以於該處開立branch以便保存 ####

$git checkout -b {{branch-Name}} ##於此處開設名稱為{{branch-Name}}的分支

$git checkout {{commit-id}} {{file-name}} ##回復特定檔案，且回復到某個commit狀態，之後git commit -am即可，如果後悔了可以透過 $git checkout head {{file-name}} 再次回復

# Git Revert

$git revert Head ##回復至上一個commit，此處的回復並不是真的回復，而是退版重新commit，git log亦會顯示，換句話說，用這個方式進行回復亦可檢視之前的snapshot

# Git Reset

同Revert，但是退回方式是直接抹去

默設為Mixed mode，可手動調整為soft or hard

差別如下：

soft     工作目錄：不變  暫存目錄：不變

mixed    工作目錄：不變  暫存目錄：捨去

hard     工作目錄：捨去  暫存目錄：捨去


$git reset Head --{{mode}}

# Git Clean

Git Clean用於刪除Git位址中沒有被追蹤的檔案，配合reset --hard可以做到「完全」回復到某一版本。

$Git Clean -n ##顯示會被刪除的檔案，並不會實際刪除，換言之這是個演習。

$Git Clean -f {{path}} ##實際刪除檔案//實際刪除特定目錄檔案

$Git Clean -df ##刪除當前目錄未追蹤的文件或目錄

$Git Clean -xf ##刪除當前目錄未追蹤的文件或目錄，即使已定義在git ignore下一樣刪除

##進行Git Clean的時候並不會對已設定在git ignore的檔案進行刪除

# Git Pull/Push

$Git pull origin {{遠端主機名}} {{遠端Branch name}}:{{本地Branch name}} 
遠端主機名預設為origin

$Git push origin {{遠端主機名}} {{遠端Branch name}}:{{本地Branch name}} 

遠端https://blog.longwin.com.tw/2013/11/git-create-remote-branch-2013/