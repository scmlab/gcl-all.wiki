# GCL 在 Windows 上原生建置與測試

這份文件記錄 2026-12 在這台 Windows 11 電腦上的做法：不用 WSL，也不用 Docker，直接在 Windows 上建置 `gcl.exe` 和 VS Code extension，再進行測試。

建置步驟參考 `.github/workflows/build-native.yml` 裡的 `windows-amd64` job，只是改成在本機執行。

---

## 1. 安裝工具

以下指令在 PowerShell 7 執行。安裝程式跳出 UAC 視窗時，需要手動按確認。

```powershell
winget install --id Git.Git -e --source winget
winget install --id commercialhaskell.stack -e --source winget
winget install --id OpenJS.NodeJS.24 -e --source winget
winget install --id Microsoft.VisualStudioCode -e --source winget
winget install --id GitHub.cli -e --source winget   # 選用，開 issue 和 PR 用
```

注意事項：

- **Node 要用 24，不要用最新的 LTS（26）。** Node 25 之後不再附帶 corepack，而專案透過 corepack 取得 pnpm（版本由 `package.json` 的 `packageManager` 指定）。
- **不用自己安裝 GHC。** stack 會依 `stack.yaml` 的 resolver（lts-23.28，GHC 9.8.4）自動下載 GHC 和 MSYS2 工具鏈，放在 `%LOCALAPPDATA%\Programs\stack\x86_64-windows\`。
- 裝完之後，已經開著的終端機看不到新的 PATH。可以重開終端機，或在目前的視窗執行：

  ```powershell
  $env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
  ```

### pnpm（不需要系統管理員權限）

`corepack enable` 預設會把 pnpm 寫進 `Program Files`，那需要系統管理員權限。改成放在使用者自己的目錄，再把這個目錄加進使用者 PATH：

```powershell
$shim = "$env:LOCALAPPDATA\corepack-shims"
New-Item -ItemType Directory -Force $shim | Out-Null
corepack enable pnpm --install-directory $shim
[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path','User') + ";$shim", 'User')
$env:Path += ";$shim"
pnpm --version
```

---

## 2. 取得原始碼

```powershell
git clone https://github.com/LCamel/gcl-all $HOME\vc\gcl-all
cd $HOME\vc\gcl-all
```

---

## 3. 建置 language server（gcl.exe）

```powershell
cd gcl
stack build gcl:exe:gcl --no-system-ghc --install-ghc --copy-bins --local-bin-path dist
```

- 產出檔案是 `gcl\dist\gcl.exe`。
- 為什麼要加這些參數：
  - `stack.yaml` 設了 `system-ghc: true`。在 Windows 上要用 `--no-system-ghc --install-ghc`，讓 stack 自己管理 GHC。
  - `stack.yaml` 也設了 `build.test: true`。只建置 `gcl:exe:gcl`，就不會一起編譯並執行測試；目前測試裡有已知會失敗的案例，見 `gcl/failed_test_cases.md`。
- 第一次建置要下載 GHC 並編譯所有相依套件，需要 20 分鐘以上。之後只改 server 的程式碼，重跑同一行指令就好。

---

## 4. 建置 VS Code extension（.vsix）

```powershell
cd ..\gcl-vscode
pnpm install --frozen-lockfile

# 放入剛建好的 server
New-Item -ItemType Directory -Force bin | Out-Null
Copy-Item ..\gcl\dist\gcl.exe bin\gcl.exe

# 放入 z3 4.16.0（版本與 CI 相同）
$z3 = "z3-4.16.0-x64-win"
Invoke-WebRequest "https://github.com/Z3Prover/z3/releases/download/z3-4.16.0/$z3.zip" -OutFile "$env:TEMP\$z3.zip"
Expand-Archive "$env:TEMP\$z3.zip" "$env:TEMP\z3x" -Force
Copy-Item "$env:TEMP\z3x\$z3\bin\z3.exe" bin\z3.exe
Copy-Item "$env:TEMP\z3x\$z3\LICENSE.txt" bin\z3-LICENSE.txt

pnpm run compile
pnpm exec vsce package --target win32-x64 --skip-license --no-dependencies -o gcl-vscode-win32-x64.vsix
```

- 產出檔案是 `gcl-vscode\gcl-vscode-win32-x64.vsix`，大約 23 MB。
- `pnpm run compile` 會先做型別檢查，再用 esbuild 打包。

---

## 5. 安裝到 VS Code 並手動測試

```powershell
code --install-extension gcl-vscode-win32-x64.vsix --force
```

裝完後重新載入 VS Code 視窗，打開專案資料夾，例如 `gcl\examples`。

- **第一次打開資料夾時要選擇信任。** 在 Restricted Mode 下，extension 不會啟動。
- **打開 `.gcl` 檔就會載入。** server 收到 `textDocument/didOpen` 就會載入檔案並證明，不必先按 Reload。
- 快捷鍵：
  - `Ctrl+C Ctrl+L`：Reload
  - `Ctrl+C Ctrl+R`：Refine，游標要放在 spec 裡
  - 命令面板裡的「GCL: Restart GCL Server」：重啟 server
- server 的 log 在 Output 面板的「GCL LSP Server」頻道。crash 時會看到 `FATAL ERROR in handler`。
- 證明比較久的檔案可以調大 SMT timeout。在使用者 `settings.json` 加入：

  ```json
  { "gcl-vscode.SMTTimeoutMs": 10000 }
  ```

- 只改了 server 的話，可以不重新打包，直接在 VS Code 設定 `gcl-vscode.gclPath` 指向 `gcl\dist\gcl.exe`，再執行「Developer: Reload Window」。

---

## 6. 不經過 VS Code 的自動化測試（模擬 LSP client）

找 crash 時不經過 UI，而是用 Node 腳本扮演 VS Code：直接啟動 `gcl.exe --stdio`，透過 stdin/stdout 送 LSP 訊息（`Content-Length` 格式），並用環境變數 `SBV_Z3` 指定 z3 的位置，跟 extension 的做法一樣。

腳本放在 [`.claude-drafts/fuzz-tools/`](fuzz-tools/)，跟這份文件一樣不會進 git。腳本需要的 `gcl.exe` 和 `z3.exe` 路徑由參數傳入；只有 `campaign.sh` 和 `corpus.txt` 寫死了這台電腦的路徑。

| 腳本 | 用途 | 用法 |
|---|---|---|
| `scenario.js` | 照劇本操作：開檔、reload、refine、hover、編輯。會套用 server 送來的 `workspace/applyEdit`，例如把 `?` 展開成 `[! !]` | `node scenario.js <gcl.exe> <z3.exe> <scenario.json>` |
| `repros.js` | 產生各個已知問題的最小重現劇本（`r0`、`rA` 到 `rE`、`rH` 的 `.json`），交給 `scenario.js` 執行 | `node repros.js` |
| `lspfuzz.js` | 隨機操作：對一個檔案做隨機編輯和隨機請求，記錄 crash 和沒有回應的請求 | `node lspfuzz.js <gcl.exe> <z3.exe> <file.gcl> <seed> <steps> <outDir>` |
| `campaign.sh` | 平行執行大量 `lspfuzz.js`，對象是 `gcl\examples\*.gcl` × 多個 seed。要用 Git Bash 執行 | `bash campaign.sh <seedFrom> <seedTo> <steps> <outDir> <parallel>` |
| `loadfuzz.js` | 變異測試：從 `corpus.txt` 列出的程式隨機變異後載入，遇到 crash 或卡住會重啟 server，並存下 `crash-*.json` 和 `hang-*.json` | `node loadfuzz.js <gcl.exe> <z3.exe> corpus.txt <seed> <minutes> <outDir>` |
| `minimize.js` | 用 ddmin 縮小造成 crash 的程式，直到再刪就不會 crash。第 4 個參數是錯誤訊息的片段；傳 `HANG` 則改為判斷 15 秒內沒有回應。設 `LINES_ONLY=1` 只以整行為單位刪除 | `node minimize.js <gcl.exe> <z3.exe> <case.json或.gcl> <signature或HANG>` |
| `probe.js` | 開檔並 reload，把 server 20 秒內送出的所有訊息印出來。環境變數 `RL` 設定 `SMTReductionLimit` | `node probe.js <gcl.exe> <z3.exe> <file.gcl>` |

範例：重現「未宣告名稱」那個 crash（LCamel/gcl-all#2）。

```powershell
cd $HOME\vc\gcl-all\.claude-drafts\fuzz-tools
node repros.js
node scenario.js ..\..\gcl\dist\gcl.exe ..\..\gcl-vscode\bin\z3.exe rA.json
```

目前已知的問題都開在 LCamel/gcl-all#1 到 #6。每個 issue 都附有最小重現程式。

### 判斷 crash 和卡住

- **crash**：`gcl.exe` 程序結束（exit code 1），stderr 出現 `FATAL ERROR in handler`。server 處理請求時遇到 Haskell 的 `error` 會記下這行再重新丟出例外，所以整個程序會結束。
- **卡住**：程序還在執行，但 `gcl/reload` 超過 15 秒沒有回應。
- 跑長時間的 fuzz 前，先把 Windows 的睡眠關掉或延後。之前有一次長時間測試被系統睡眠打斷，看起來很像整台當機。

---

## 7. 跟 upstream 比對

確認問題在 upstream（scmlab/gcl-all）是否已經修好時，可以另外建一個 worktree 來建置，不會動到目前的工作目錄：

```powershell
git remote add upstream https://github.com/scmlab/gcl-all   # 只需要做一次
git fetch upstream
git worktree add <某個目錄> upstream/main --detach
cd <某個目錄>\gcl
stack build gcl:exe:gcl --no-system-ghc --install-ghc --copy-bins --local-bin-path dist
```

再把上面腳本的 `<gcl.exe>` 參數換成新建出來的那個檔案。用完後執行 `git worktree remove <某個目錄>`。
