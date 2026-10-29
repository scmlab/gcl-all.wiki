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
