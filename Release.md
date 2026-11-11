# Release 流程

以下以發布 `v0.0.4` 為例，採用「版本更新先 merge 回 main，再建立 tag」的流程，讓 main 保留正式版本的更新紀錄。

所有指令都在 repository 根目錄執行。此 repository 的 `upstream` 是 `scmlab/gcl-all`，`origin` 是自己的 fork；以下 branch 和 tag 都推送到 `upstream`。

## 1. 從最新 upstream main 開 release branch

```bash
git fetch upstream
git switch -c release/v0.0.4 upstream/main
```

`fetch` 會更新 `upstream/main`，不會自動更新 local main。上述指令直接以 `upstream/main` 作為 release branch 的起點。

## 2. 更新 extension version

將 `gcl-vscode/package.json` 的 `version` 改成：

```json
"version": "0.0.4"
```

VSIX 的版本由這個欄位決定；建立 tag 不會自動修改版本號。Package version 使用 `0.0.4`，對應的 Git tag 使用 `v0.0.4`。

## 3. Commit 並推送 release branch

```bash
git add gcl-vscode/package.json
git commit -m "Bump extension version to 0.0.4"
git push upstream release/v0.0.4
```

## 4. 開 PR 並 merge 回 main

在 `scmlab/gcl-all` 建立 PR：

- Source branch：`release/v0.0.4`
- Target branch：`main`

等 PR 的 CI 通過後 merge。

## 5. 在合併後的 main 建立並推送 tag

確認版本更新已經 merge，再執行：

```bash
git fetch upstream
git tag -a v0.0.4 upstream/main -m "Release v0.0.4"
git push upstream refs/tags/v0.0.4
```

第一行更新 `upstream/main`。第二行在本機建立 annotated tag，指向更新後的 `upstream/main` commit，並記錄 tag 的建立者、時間與訊息。第三行只將這個 tag 推送到 `upstream`，不會更新 main branch。

Tag 指向 commit，不隸屬任何 branch。這個流程選擇在已納入 main 的版本更新 commit 上打 tag。

## 6. 確認 release 成功

推送 `v0.0.4` tag 後，會觸發 [Build native workflow](https://github.com/scmlab/gcl-all/actions/workflows/build-native.yml)。

等四個平台的 build 和 Publish GitHub Release job 成功後，到 [GitHub Releases](https://github.com/scmlab/gcl-all/releases) 確認 `v0.0.4` 已建立，並包含：

- 4 份平台對應的 VSIX：Linux x64、Linux arm64、macOS arm64、Windows x64。
- 4 份對應平台的 backend binary 壓縮檔。

目前 workflow 只自動發布 GitHub Release；VS Code Marketplace 由維護者依下一節手動更新。

## 7. 手動更新 VS Code Marketplace

從 GitHub Release 的 `v0.0.4` 下載以下四個平台的 VSIX：

| 平台 | 檔案 |
| --- | --- |
| Linux x64 | `gcl-vscode-linux-x64.vsix` |
| Linux arm64 | `gcl-vscode-linux-arm64.vsix` |
| macOS arm64 | `gcl-vscode-darwin-arm64.vsix` |
| Windows x64 | `gcl-vscode-win32-x64.vsix` |

接著由具有 `scmlab` publisher 發布權限的維護者操作：

1. 開啟 [scmlab publisher 管理頁](https://marketplace.visualstudio.com/manage/publishers/scmlab) 並登入。
2. 在 extension 清單中找到 `gcl-vscode`。
3. 點選該 extension 旁的 `...`（`More Actions...`），再選 `Update`。
4. 選取其中一個平台的 `.vsix`，依畫面完成上傳，並確認該檔案通過 Marketplace 驗證。
5. 重複 `More Actions...` → `Update`，逐一上傳其餘平台的 `.vsix`，直到四個檔案全部完成。
6. 確認 Marketplace 上的 `0.0.4` 已包含上述四個平台，且沒有驗證失敗的套件。

四個 VSIX 都使用相同的 extension version `0.0.4`，各自包含 CI 打包時指定的 target platform，全部上傳到同一個 `gcl-vscode` extension。VS Code 會依執行 extension 的平台選擇對應套件。[官方 platform-specific extensions 說明](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#platform-specific-extensions)

<br>
<br>
<br>
<br>

## 在自己的 fork repo 驅動 build 並下載測試

這個流程用來測試尚未 merge 的 branch。將 branch 推送到自己的 `origin`，再手動執行 `Build native`，從該次 run 下載平台對應的 VSIX。測試用 build 不需要更新 extension version 或建立 release tag。

以下以 fork `YOUR_GITHUB_USER/gcl-all`、branch `my-test-branch` 為例；請替換成自己的 GitHub 帳號與待測 branch 名稱。

### 1. 準備 fork 與待測 branch

1. 到自己的 fork repo 開啟 **Actions**。第一次使用時，依頁面提示啟用 fork 的 workflows。
2. 確認 fork 的 default branch（通常是 `main`）已包含 `.github/workflows/build-native.yml`，且有 `workflow_dispatch` trigger；待測 branch 也要有這份 workflow。若缺少，先同步 upstream 的 workflow 更新。[GitHub 手動執行 workflow 說明](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
3. 將待測修改 commit，並把 branch 推送到 `origin`：

```bash
git push -u origin my-test-branch
```

GitHub Actions 只會取得已推送的 commit；local working tree 與 staging area 的修改不會進入 build。單純 push branch 不會觸發目前的 `Build native`，還需要下一步的手動操作。

### 2. 在自己的 fork 手動觸發 build

1. 開啟 `https://github.com/YOUR_GITHUB_USER/gcl-all/actions`，確認目前位於自己的 fork。
2. 在左側選擇 **Build native**。
3. 點 **Run workflow**，在 branch 選單選擇 `my-test-branch`，再按 **Run workflow**。
4. 開啟新產生的 run，確認 branch 與 commit 是本次要測試的版本。

目前一次會建置 Linux x64、Linux arm64、macOS arm64、Windows x64 四個平台。以 branch 手動執行時，`Publish GitHub Release` job 顯示 `skipped` 是預期結果；VSIX 會放在 Actions artifacts。

也可以使用 GitHub CLI。首次使用先執行 `gh auth login`，登入後以 `-R` 明確指定自己的 fork：

```bash
gh workflow run build-native.yml \
  -R YOUR_GITHUB_USER/gcl-all --ref my-test-branch

gh run list -R YOUR_GITHUB_USER/gcl-all \
  --workflow build-native.yml --branch my-test-branch --limit 5
```

### 3. 手動下載測試用 VSIX

1. 確認目標平台 job 的 **Build VSIX** 與 **Upload VSIX artifact** steps 都已成功。
2. 回到該次 run 的摘要頁，在 **Artifacts** 區塊下載對應套件：

| 平台 | Artifact 名稱 | 解壓後的 VSIX |
| --- | --- | --- |
| Linux x64 | `gcl-vscode-linux-x64` | `gcl-vscode-linux-x64.vsix` |
| Linux arm64 | `gcl-vscode-linux-arm64` | `gcl-vscode-linux-arm64.vsix` |
| macOS arm64 | `gcl-vscode-darwin-arm64` | `gcl-vscode-darwin-arm64.vsix` |
| Windows x64 | `gcl-vscode-win32-x64` | `gcl-vscode-win32-x64.vsix` |

下載 Actions artifact 需要登入 GitHub，且具有該 repo 的 read access；public repo 也需要登入。[GitHub artifact 下載說明](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)

從瀏覽器下載的 artifact 是 ZIP，先解壓取得 `.vsix`；`.vsix` 本身不用解壓。即使其他平台失敗或被取消，只要目標平台已成功上傳 artifact，仍可下載該產物。

若使用 CLI，將 `RUN_ID` 換成這次 run 的 ID。以下下載 Windows x64 套件；其他平台請依上表替換 artifact 名稱：

```bash
gh run download RUN_ID -R YOUR_GITHUB_USER/gcl-all \
  -n gcl-vscode-win32-x64 -D artifacts/windows
```

`-n` 指定要下載的 artifact；`-D artifacts/windows` 指定本機下載目錄，目錄名稱與套件的平台或架構無關。`gh run download` 會解開 artifact 的外層 ZIP，在該目錄取得 `.vsix`。若省略 `-D`，只下載一個 artifact 時，內容會解壓到目前目錄。

### 4. 在目標平台安裝並測試

1. 在目標電腦的 VS Code 執行 **Extensions: Install from VSIX...**，選擇下載的 `.vsix`。套件平台與架構需對應該 VS Code extension host。
2. 若 `gcl-vscode.gclPath` 或 `gcl-vscode.SMTProverPath` 有自訂值，將其清空，讓 extension 使用這次 VSIX 內附的 GCL backend 與 Z3。
3. 執行 **Developer: Reload Window**。
4. 使用目標電腦的本機資料夾開啟 `.gcl`，執行 **GCL: Reload** 與該 branch 要驗證的操作。測 Windows 時，使用 Windows 本機的 VS Code extension host；若連到 WSL 或 Dev Container，執行環境會不同。
5. 檢查 **Output → GCL LSP Server**，並記錄 run 的 commit、測試平台與結果。

VSIX 手動安裝方式另見 [VS Code 官方說明](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace#install-from-a-vsix)。