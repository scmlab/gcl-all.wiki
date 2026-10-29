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

目前 workflow 會自動發布 GitHub Release，沒有自動發布到 VS Code Marketplace 的步驟。
