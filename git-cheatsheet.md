# Git 主要命令速查

以本倉庫為例：`C:\Users\iwang\Documents\opencode`，遠端 `origin = https://github.com/sea-right/opencode.git`。

## 0. 設定與起步

| 命令 | 用途 |
|---|---|
| `git --version` | 看版本 |
| `git init` | 把目前資料夾變成 Git 倉庫（只做一次） |
| `git clone <網址>` | 把遠端倉庫整份抓到本機 |
| `git config --local user.name "..."` / `user.email "..."` | 設定這個倉庫的提交身分 |
| `git status` | 最常用：現在在哪個分支、哪些檔改了/暫存了 |

## 1. 查看與比對

| 命令 | 用途 |
|---|---|
| `git status -sb` | 精簡狀態 + 追蹤關係（`## main...origin/main`） |
| `git branch --show-current` | 只印出目前分支名 |
| `git diff` | 尚未暫存的改動（工作區 vs 暫存區） |
| `git diff --staged` | 已暫存、尚未 commit 的改動 |
| `git log --oneline --decorate -3` | 最近 3 筆提交（含分支/遠端標記） |
| `git branch -a` | 列出本機 + 遠端追蹤分支 |

## 2. 日常修改閉環（核心）

```powershell
git add README.md        # 暫存指定檔；git add . = 暫存全部改動
git status               # 確認進入 Changes to be committed
git commit -m "簡短說明"  # 建立提交（版本快照）
git push                 # 上傳到遠端（已設追蹤時）
```

三個區域要分清楚：

- **工作區**：你直接編輯的檔案
- **暫存區（staging）**：`git add` 放進去的東西
- **版本庫（commit）**：`git commit` 產生的快照

## 3. 撤回 / 還原（出錯時用）

| 命令 | 用途 |
|---|---|
| `git restore 檔名` | 丟掉工作區尚未暫存的改動 |
| `git restore --staged 檔名` | 從暫存區移出，但保留檔案內容 |
| `git commit --amend -m "新訊息"` | 修正最近一筆 commit 的訊息或內容（未 push 前） |
| `git revert <commit>` | 用一個新提交抵消某次提交（安全，適合已 push 的） |
| `git reset --hard <commit>` | 把目前分支直接倒回去（會刪掉後面改動，慎用） |

口訣：還沒 push 可改歷史；已 push 用 `revert`，不要用 `reset --hard`。

## 4. 分支

| 命令 | 用途 |
|---|---|
| `git switch -c practice/notes-1` | 建立並切換到新分支（等於舊寫法 `git checkout -b`） |
| `git switch main` | 切換到 `main` |
| `git branch` | 列出本機分支 |
| `git branch -d 分支名` | 刪已合併的分支（未合併會拒絕，安全） |
| `git branch -D 分支名` | 強制刪除（未合併也能刪，慎用） |
| `git merge 分支名` | 把指定分支合併進目前所在分支 |

## 5. 遠端與同步（GitHub）

| 命令 | 用途 |
|---|---|
| `git remote -v` | 看遠端名稱與網址（`origin`） |
| `git fetch origin` | 只抓取遠端最新紀錄，不改你的工作區 |
| `git pull` | `fetch` + 合併/快轉到目前分支 |
| `git push -u origin 分支名` | 首次推送並綁定追蹤；之後只要 `git push` |
| `git push origin --delete 分支名` | 刪除遠端分支 |
| `git fetch --prune` | 清掉本機殘留的「遠端已刪」追蹤紀錄 |
| `git ls-remote --heads origin` | 直接問 GitHub 目前有哪些分支 |

`fetch` vs `pull`：`fetch` 只是更新 `origin/main` 這類紀錄；`pull` 會再把它合進你目前的分支。

## 6. GitHub 協作（平台功能，不是 git 本身）

1. `git push -u origin <分支>` 推上去
2. GitHub 網頁開 Pull Request（base `main` ← compare 你的分支）
3. 審查 diff → Merge pull request → 可選 Delete branch
4. 本機：`git switch main` → `git pull` → `git branch -d <分支>`

## 7. 常見小提示

- `LF will be replaced by CRLF`：Windows 換行警告，無害。
- `Your branch is up to date with 'origin/main'`：只比對上次抓下來的紀錄，不代表 GitHub 沒新東西；要確認請 `git pull` / `git fetch`。
- `git branch -d` 成功 = 該分支已合併；這也可用來驗證是否已合併。
- 提交訊息建議用動詞開頭：`docs: ...`、`feat: ...`、`fix: ...`。

## 8. 名詞直覺理解：fetch / merge / pull / watch

- **`fetch`** = 把遠端的東西**取回來**（放在門口籃子，還沒搬進房間；只更新遠端紀錄，不改工作區檔案）。
- **`merge`** = 把**某個指定的分支/提交**併進你**目前所在的分支**（本機分支也能合，不一定來自遠端）。
- **`pull`** = `fetch` + `merge`（先取回遠端更新，再把它併進本機目前分支）。
- **`watch`**（GitHub 網頁按鈕）= 訂閱通知（有新 issue / release 通知你），跟拉程式碼無關。

為什麼 `fetch` 不叫 `watch`：`fetch` 英文本意是「去把東西叼/取回來」，它會真的下載並寫入 `.git` 資料，不是純看；而 `watch` 這個名字在 GitHub 已被「訂閱通知」佔用。
