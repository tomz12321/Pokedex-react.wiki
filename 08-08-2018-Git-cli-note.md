# git
* git 包含四種物件 (object)，分別為 commit、tree、blob 及 tag commit 
> tree (包含檔案列表、原始檔名、檔案對應的 blob) 

> blob (原文) tree 可包含 blob 也可包含其他 tree 

> 每次 commit 會產生一個 Snapshot

* git remote
* 輸入 git branch -a 會出現
*master
remotes/origin/master
origin/master 中，origin 為遠端倉庫名稱，master 為遠端倉庫的分支名稱，本地以 name/branch 的格式引用遠端分支 本地的 master 分支，也叫作 origin/master 分支的跟踨 (tracking)分支。
* git remote add <name> <url>：在本地建立一個遠端倉庫的引用 git checkout -b <branch_name> remote/name：建立一個遠端分支 (remote/name)的本地跟踨 (tracking)分支 
* git push <remote_name> <src>:<des>：remote_name 為遠端倉庫名，src 為本地分支名，des 為遠端分支名 (因此git push origin master = git push origin master:master) 
* git push <remote_name> :<des>：刪除一個遠端分支，即把一個空內容 push 到遠端分支 (des 前面的 src 為空)
.gitignore 設定
ignore bin、gen、.classpath及.project
.gitignore
bin
gen
.classpath
.project

# Local
* git stash 獲取工作目錄的 dirty state (修改過的被追蹤檔和暫存的變更) 並將它保存到 一個未完成變更的堆疊(stack)中 
* git stash list git stash apply stash@{x} apply 第x個 stash git status 查詢目前 Git 的狀態 
* git add test.rb 把 test.rb 加入追蹤 
* git add -u . git rm test.rb 從 index 及工作目錄中移除 
* git rm --cached test.rb 從 index 中移除 
* git mv test.rb t.rb 改檔名
* git branch 列出所有的 branch 並告訴你目前正在哪個 branch git branch {branch_name} 建立分支
*  git branch -d {branch_name} 刪除分支
*  git branch -D {branch_name} 刪除未合併過的分支 
* git branch -m {old_branch} {new_branch} rename branch git branch {branch_name} {SHA1} 救回分支 
* git branch {branch_name} {commit_id} 基於該 commit 建立分支
* git checkout -b {branch_name} 建立分支並切換到該分支 git checkout cat 切換到 cat 這個 branch 
* git checkout {commit_id} 切換到該 commit， 會被提示工作目錄已經進入了所謂的 detached HEAD 狀態， 這是一種「目前工作目錄不在最新版」的提示， 若再 commit 則後面較新的 commit 會消失， 所以通常切換後會先建立 branch。 
* git checkout -b {local_branch_name} {remote_branch_name} = git checkout {remote_branch_name_without_remote}
* git reflog 找出分支
* git reset 重置目前工作目錄的索引狀態 git reset --hard xxxx 回到 xxxx commit git reset --hard ORIG_HEAD 回到上一版 git checkout HEAD test.rb 還原 test.rb 至上一次 commit 時的版本
* git commit -m "Add test.rb to test git function" 提交 
* git commit --amend 修改上次 commit 說明， 並把目前紀錄在索引中的變更檔案， 全部添加到當前最新版之中。
*   git merge {branch_name} 合併 branch，預設為 
* --commit git merge --no-commit {branch_name} 僅改變目前分支的工作目錄內容，不自動進行 commit git merge -m "comment" 自動 commit 時加入註解
* git log 查看過去 commit 的紀錄 
* git log test.rb 查看 test.rb 過去 commit 的記錄
* git show {hash} 顯示該筆 commit 詳細資訊 
* git show-branch --more=10 顯示近 10 筆的 commit 
* git diff {old_hash} {new_hash}
*  git diff diff working directory & staging area
*  git diff —-staged diff staging area 與最近的 commit
* git config 新增設定 git config --unset 移除設定
* gitk --all 最基本的 Git GUI 叫做 gitk git cherry-pick A^..B cherry-pick 從 A commit 到 B commit

# Remote
* git push origin master git pull origin master = git fetch origin
* git merge master origin/master
* git push origin +master 強制 push = git push -f origin master
* git remote
*  git remote add new-branch http://git.example.com.tw/project.git 增加遠端 Repository 的 branch (origin -> project) 
* git remote show 秀出現在有多少 Repository
*  git remote rm new-branch 刪掉
*  git remote update 更新所有 Repository branch
*  git remote set-url origin git://new.url.here 更改 origin 對應之 url 
* git branch -r # 列出所有 Repository branch 
* git branch -vv 查看 local branch 對應的 remote branch 名稱