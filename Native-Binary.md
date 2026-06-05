# GCL Native 分發路線（不依賴 Docker）— v3

> 假設情境：未來會整合 **z3**（透過 sbv），且目標是「使用者不需要安裝 Docker 就能用」。
> 本文整理 native 路線的可能作法、共通問題、macOS 簽章背景、授權，並以一條核心原則貫穿。
>
> v3 相對 v2 的新增：**核心原則（hazard minimization）**、**體積優化用 link-time flags 而非 strip**、
> **作法 A 的 macOS 簽章分析**、**授權（z3 / docker）小節**；並把 §5 macOS 簽章改寫為「兩個關卡」精簡版。

---

## 0. 核心立場：native 連在最好的局都難 → hazard minimization

本文的判斷由一條原則貫穿：

> **即便把所有有利條件都發給你，native binary 分發依然困難。**
> 因此在這條「本質困難、且已塞滿強制 hazard」的路上，正確姿態是**減少 hazard 的表面積**（hazard minimization），
> 而非「我有能力管理每個 hazard」。

推論出兩條操作守則：

1. **強制的 hazard**（如 macOS `codesign`）—— 躲不掉，乖乖做對。
2. **可選的、會新增 hazard 表面積的步驟** —— 預設不做。**尤其要警惕「排對順序就不會出事」的假免費**：
   它當下不壞，卻**植入一條隱形的順序約束**，半年後某人重排 CI / 多插一步時才爆，且徵狀莫名（如 `Killed: 9`）。

本文中 `strip`（§4.6）與 `lipo`（§4.1）就是「可省略、會新增 hazard」的典型，後面會具體說明該如何避開。

---

## 0.1 已驗證的專案事實（這就是「最寬容的局」）

GCL 剛好握有一手好牌——但即使如此，§4 的核心成本仍在：

- **無 Template Haskell**：`src/` 下 `LANGUAGE TemplateHaskell` pragma 數為 **0**。
  → TH「需在 host 執行 target 程式碼」是 GHC 交叉編譯最大障礙，**GCL 沒這包袱**。
- **有 `flake.nix`，但只是 devShell**：`flake-utils` 的 `eachDefaultSystem` 提供 GHC 9.8.4 + HLS，
  **目前不含 `pkgsCross` 交叉編譯設定**。→ 地基在，pipeline 仍需自己搭。
- **FFI 僅 `network`**（解析到系統 libc/libSystem，非外部 dylib）；`sbv`/`libBF` 在 `stack.yaml` 是死 pin、未被 import。
  → native 分發**沒有外部 dylib 要 bundle**（macOS `otool -L` 預期只見系統庫）。
- resolver `lts-23.28` → **GHC 9.8.4**，用 `ghc-bignum`（native），**不連 libgmp**。

> 換句話說：dyld 地獄、libgmp、TH 這些常見大坑 GCL 都沒有。**而它仍然難——這正是 §0 原則的證據。**

---

## 1. 先界定：要送到使用者機器的有三樣東西

| # | 產物 | 性質 | 誰負責 build |
|---|------|------|-------------|
| 1 | **Extension**（TS/JS） | 跨平台，但 VSIX 可做成 platform-specific | 你（編 JS，容易） |
| 2 | **GCL LSP server**（Haskell native binary） | **per-platform** | **你**（見 §4.1） |
| 3 | **z3**（native binary） | per-platform，但**官方已出預編檔** | Z3 team（你只下載） |

**所有「作法」的差別，只在於 #2 和 #3 怎麼跟 #1 一起送達。** #1 本身永遠是一份 JS。

z3 用法：sbv 是 **spawn `z3` 外部執行檔、走 SMT-LIB2 over stdio**，**不是** FFI 連 `libz3`。
走 process 模式可保住「無外部 dylib」（改用 Haskell `z3` 套件的 FFI 綁定會把 `libz3.dylib` 依賴拉回來，不建議）。

---

## 2. 三條主要作法

### 作法 A：每平台一個 VSIX（全部打包進去）

`vsce package --target <platform>` 各出一份 VSIX，裡面綁好該平台的 gcl server + z3。
Marketplace 原生支援 platform-specific extension，**自動**依使用者 OS/arch 發對的那份。
平台 target：`win32-x64/arm64`、`linux-x64/arm64/armhf`、`alpine-x64/arm64`、`darwin-x64/arm64`。

- ✅ 從 Marketplace 裝 → 全部到位、**離線可用**、不需 runtime 下載
- ✅ extension / server / z3 **版本原子綁定**
- ✅ **這也是 rust-analyzer 歷經作法 B 的 proxy/離線痛點後最終轉向的模式**
- ❌ 你得**為每平台產出 Haskell server**（CI 矩陣或交叉編譯 + 簽章，最貴）
- ❌ VSIX 肥；每次 release 發 N 份

### 作法 B：一份 universal VSIX + runtime 動態下載

單一 VSIX（純 JS、很小）。啟動時偵測平台，下載對應的 gcl server 與 z3。

- ✅ 只發**一份** VSIX；初始安裝小
- ✅ macOS 上**程式化下載 → 不被 quarantine**（§5）→ Gatekeeper 不擋
- ✅ server 可獨立於 extension 更新
- ❌ 要寫**下載 / 快取 / 版本對齊 / checksum / proxy**邏輯
- ❌ 首次啟動**需要網路**（企業防火牆、proxy、GitHub rate limit、離線環境會咬）
- ❌ **build 問題沒消失**——照樣得在某處產出 per-platform server binary

> **現狀（v2 起修正）**：作法 B 的代表是 **HLS（`vscode-haskell`）**。
> **rust-analyzer 已放棄此模式、改用作法 A**，正因下載模式受企業防火牆/proxy/rate limit/離線之苦。
> **gopls 也不是此模式**——它靠使用者的 Go toolchain 從源碼編（`go install`）。
> 選作法 B = 走上 rust-analyzer 後來放棄的路，要正視那些痛點。

### 作法 C：一份 universal VSIX + 委派套件管理器

GCL 沒有「ghcup for gcl」，實務上退化成：叫使用者用 Homebrew / scoop / choco 自己裝 gcl + z3，extension 只在 PATH 找。

- ✅ 你寫的程式最少；簽章/平台問題甩給套件管理器
- ❌ 只覆蓋你有維護 package 的平台；使用者要**手動裝**；體驗破碎

> **不採用 fallback ladder（原 v3 的「作法 D」已移除）**：ladder 的第一階是「PATH/env 已有 gcl 就用」，
> 但對 end-user 工具而言，**使用者本機幾乎不可能事先裝好 gcl**，那一階形同虛設，ladder 退化成「就是作法 B」。
> 故本文直接在 **A vs B**（C 僅作對照）之間取捨，不再包裝成 D。

---

## 3. 對照表

| | A 每平台 VSIX | B 動態下載 | C 委派套件管理器 |
|---|---|---|---|
| 發佈幾份 | N 份 VSIX | **1 份** | 1 份 + N 個 package |
| 首次需網路 | 否（離線） | **是** | 是 |
| macOS quarantine | VSIX 解出通常也不 quarantine | **下載即免疫** | 套件管理器處理 |
| 版本對齊 | **原子綁定，最穩** | 要 runtime 協商 | 最易錯配 |
| 你的程式量 | vsce 打包腳本 | TS 下載邏輯 | 最少 |
| VSIX 大小 | 肥 | 小 | 小 |
| 仍要產出 server? | **要** | **要** | 要（或社群 build） |
| 業界現狀 | rust-analyzer 現用 | HLS 現用；RA 已放棄 | 部分工具輔以此法 |

---

## 4. 不論選哪個都逃不掉的問題（cross-cutting）

### 4.1 你必須產出 per-platform 的 Haskell server（核心成本）

**(a) Per-platform native runner**

| 目標 | 評級 | 說明 |
|------|------|------|
| linux-x64 / linux-arm64 | 🟢 | 已有 |
| macos-arm64 | 🟢 | `macos-14+` |
| macos-x64 | 🟠 | `macos-13`（仍在，被淘汰方向），或 arm64 runner 上跑 **x86_64 GHC under Rosetta**（模擬下原生執行，非 cross） |
| windows-x64 | 🟠 | Haskell + MSYS2 工具鏈較麻煩 |
| windows-arm64 | 🔴 | GHC 對 Windows-on-ARM（aarch64-windows）支援幾乎沒有；GHC 的 Windows 實質是 x86_64 via mingw |

> **不需要 lipo / universal binary**（呼應 §0 原則）：extension 路線（作法 A 的 `darwin-x64`/`darwin-arm64` target、
> 作法 B 的 manifest key）**本就按架構分流、各送單架構 binary**，不必把 x64+arm64 合成 fat binary。
> `lipo` 只在「一個檔案吃全部 Mac」的獨立散佈才用得到，不是這裡的情境。
> 甚至初期 **Mac 可只出 arm64**，Intel Mac 落到 docker / 自 build，連第二個架構都省——**這就是 hazard minimization 的實踐。**

**(b) 交叉編譯（cross-compile）**
GHC **可以**交叉編譯（並非「不能」），對 GCL 特別有利：無 TH（少了 cross 最大殺手）、有 `flake.nix` 地基可用 `pkgsCross`（`pkgsCross.mingwW64` 出 Windows、`pkgsCross.aarch64-multiplatform` 出 Linux-ARM）。

**但現實邊界：**
- **無法從 Linux 交叉編譯出 macOS binary**（沒 SDK、Linux 上不能 codesign）→ **mac 必有 macOS runner**，cross 救不了
- 現有 `flake.nix` 只是 devShell，**尚未含 `pkgsCross`**，要自己加
- `network` 的 C FFI 需接好 cross 的 C-toolchain（pkgsCross 可處理，非零工）

→ 實務組合：**Windows / Linux-ARM 可考慮從 Linux 交叉編譯；macOS 必有原生 runner；windows-arm64 暫時放棄。**

### 4.2 macOS 簽章
見 §5 專章。

### 4.3 Windows
unsigned exe 會被 SmartScreen / 防毒騷擾；乾淨體驗要 Authenticode 憑證（要錢）。

### 4.4 z3
- 官方出預編檔 → **你只下載不 build**，比 server 好處理
- **自帶 pinned z3 的主因是「可用性」**：使用者機器可能根本沒 z3。其次才是穩定性——sbv 走 SMT-LIB2，相近版本多半能動，但 sbv 會對未測版本噴 warning，特定 proof obligation 也可能因版本差異失敗。**建議綁定你測過的 z3 版本，別依賴使用者 PATH 上隨便的 z3。**
- z3 與 server 走**同一條交付管道**：A 一起打包、B 一起下載
- 授權見 §6。

### 4.5 Linux glibc 變異
ubuntu 上 build 的 binary 可能在舊 glibc / Alpine(musl) 跑不起來 → 靜態 musl build 或多開 alpine target。

### 4.6 binary 體積：用 link-time flags，**不要事後 strip**（呼應 §0 原則）

Haskell binary 很肥（GHC 把 RTS + 一堆 transitive package 全靜態連進來，動輒數十 MB～破百 MB），走 VSIX/下載會想瘦身。但**瘦身手段的選擇正是 §0 原則的試金石**：

| 手段 | 何時發生 | 對簽章 | 評價 |
|------|---------|--------|------|
| **事後 `strip`** | build/簽章**之後**的獨立步驟 | **破壞 ad-hoc 簽章 → 必須重簽 → 製造順序 hazard** | ❌ 避免 |
| **link-time flags** | **連結期之內** | linker 對「已縮好的 binary」蓋簽章，**後面無變動 → 零 hazard** | ✅ 正解 |
| **傳輸層無損壓縮** | 打包/下載 | 解開後位元組相同 → **簽章完好** | ✅ 縮下載體積的首選 |
| `-dynamic` 動態連結 | build | 體積掉很多，**但要求使用者有 GHC runtime libs → 重新引入 dylib 依賴** | ❌ 對分發反效果 |

**關鍵認知**：macOS 的 linker（ld64）在 Apple Silicon 上**把 ad-hoc 簽章當作連結的最後一個內部動作**。
所以只要瘦身是 **link-time 選項**，順序天生就是「縮小 → 簽章」，**簽章蓋在小 binary 上、後面沒有任何東西再動它**——
那個「strip → 簽章失效 → re-sign」的 footgun **根本不會出現**。link-time 不是「額外步驟」，它折進了 build 本身。

**具體 flags（注意 macOS ld64 ≠ GNU ld）：**

| 目的 | macOS（ld64） | Linux（GNU ld） |
|------|---------------|-----------------|
| Dead code elimination | `-split-sections` + `-optl-Wl,-dead_strip` | `-split-sections` + `-optl-Wl,--gc-sections` |
| 連結期拔 symbol | `-optl-Wl,-x` / `-optl-Wl,-S` | `-optl-Wl,-s` |

`-split-sections` 讓每函式各自成 section，linker 才能 GC 掉沒用到的整段。對 Haskell 這種肥 binary 是**最安全的瘦身：保持 self-contained、又不破壞簽章**。

> **要縮下載體積，優先靠傳輸層無損壓縮**（VSIX/下載本就是 zip/gzip）：解開到磁碟的 binary 位元組與簽章時相同。
> `strip` 唯一獨家好處只是「**磁碟上**更小」，遠不如傳輸體積重要，卻換來一個永久順序 footgun → **不划算，不做。**

---

## 5. macOS 簽章背景知識

macOS 攔 binary 的其實是**兩個不同的關卡**（常被混為一談）。看懂它們**各自何時觸發**，就知道在我們的路徑裡幾乎不用做事。

### 5.1 兩個關卡

| 關卡 | 是什麼 | **何時觸發** | 不過會怎樣 | 我們怎麼過 |
|------|--------|-------------|-----------|-----------|
| **AMFI**（kernel） | 檢查 binary 有沒有簽章 | **每次 `exec` 都檢查**，跟來源無關 | arm64 無簽章 → `Killed: 9` | **GHC linker 自動 ad-hoc 簽** ✓ |
| **Gatekeeper**（user-space） | 檢查 Developer ID 簽章 + notarization | **只在檔案被打 `com.apple.quarantine` 時才跑** | 擋下：「無法驗證開發者」 | **程式化下載不打 quarantine → 根本不觸發** ✓ |

> **所以結論很簡單**：
> 1. **GHC 幫我們簽** → 過 AMFI（binary 能在 Apple Silicon 跑）。
> 2. **extension 下載 / VS Code 解 VSIX 不打 quarantine** → **Gatekeeper 從頭到尾沒被叫起來**。
>
> 兩關都過，**Gatekeeper 在我們的路徑裡等於不存在**，那 $99/年的 notarization 也用不到。

### 5.2 那「Gatekeeper 問題」到底什麼時候才出現？

只在**檔案被 quarantine** 時——也就是**使用者改用瀏覽器下載 zip、雙擊**那種路徑。

關鍵微妙處：**GHC 的 ad-hoc 簽章足以過 AMFI，但不足以過 Gatekeeper**（ad-hoc 不是 Developer ID、也沒 notarize）。所以萬一檔案真被 quarantine 了，Gatekeeper 會檢查、發現沒 notarize → 擋。但**那不是我們的分發路徑**——我們程式化下載，Gatekeeper 連評斷的機會都沒有。

- `com.apple.quarantine` 只有「會感知 quarantine 的 app」（Safari、Chrome、Archive Utility 解壓）寫檔時才打。**curl / Node https / `git clone` / VS Code 解 VSIX** 這類程式化寫檔**不打**——這是 Apple 刻意的開發者豁免，不是 bug。
- 後備手段（若使用者真的拿到被 quarantine 的檔）：`xattr -dr com.apple.quarantine <dir>`（屬性不存在時 `xattr -d` 會回 non-zero，腳本需容錯）；或正規 notarize（Apple Developer $99/年 + `codesign --options runtime` → `notarytool submit` → `stapler staple`）。

### 5.3 你唯一真正要顧的：別把 GHC 的簽章弄壞（AMFI）

GHC 已經幫你簽好，**你要做的只是「別搞砸它」**：

- **⚠️ 最常見自爆**：對 binary 做 **`strip` 等任何改內容的事後處理** → **簽章失效** → `Killed: 9`。
  → 這正是 §4.6 主張「**用 link-time flags 而非事後 strip**」的原因：link-time 縮小被 linker 的簽章自動涵蓋，**不產生此 hazard**。
- 若無論如何都得事後處理，**務必之後重新 `codesign --force --sign - ./gcl-server`**（ad-hoc 即可）。
- **exec bit**：VSIX 解壓 / 下載解壓常掉 +x → runtime 補 `chmod 0o755`（**chmod 不改內容、不破壞簽章**，安全）。

### 5.4 作法 A vs B、可靠度

- **A vs B 沒有本質差異**：兩者都靠「程式化交付不 quarantine」過 Gatekeeper、都得 CI 端把 binary 簽好過 AMFI。差別只在 A 是 build 時封死、B 多了 runtime 下載面。簽章內嵌 Mach-O，**zip 來回無損 → 簽章在 VSIX 裡存活**。
- **唯一脆弱點是 AMFI 那關**，而且不是 Apple 政策問題，是**你自己事後 `strip` 沒重簽**的操作失誤——§4.6 的 link-time flags 從源頭消除它。
- 別混淆：Marketplace 對 VSIX 有**它自己的 signing（完整性驗證）**，跟 **Apple codesign 無關**，各管各的。

---

## 6. 授權（License）

### 6.1 z3 包進 extension（作法 A）→ 可以，MIT

Z3 官方 `LICENSE.txt` 是 **MIT License，著作權人 Microsoft Corporation**。MIT 明確允許 redistribution / 商用，**唯一義務是附上著作權聲明 + 授權條文**。

- **作法 A（bundle 進 VSIX）**：你在 redistribute z3 → 放一份 **`ThirdPartyNotices.txt`**（含 z3 的 MIT 全文 + `Copyright (c) Microsoft Corporation`），或把 z3 的 `LICENSE.txt` 隨 binary 一起放進 VSIX。
- **作法 B（runtime 從 z3 官方 release 下載）**：嚴格說你沒在自己 package 裡 redistribute → 義務更輕，但仍建議於 ThirdPartyNotices 註明。
- **無 GMP 污染**：z3 官方 release 刻意用內建 arithmetic（非外部 GMP）以保持 MIT-clean → 不會被 GMP 的 LGPL 牽連。
- sbv 本身 BSD-3，編進你 Haskell binary，與「分發 z3」無關。MIT 非 copyleft，不影響你 extension 的授權。

### 6.2 Docker image 包一堆東西 → 沒問題，靠 mere aggregation

docker image 含一整套發行版（base：`mcr.microsoft.com/devcontainers/base:ubuntu-22.04` 等），授權橫跨 MIT 到 GPL/LGPL，但：

- **Mere aggregation**：GPL 程式（bash、coreutils…）與你的程式**共存於同一檔案系統不構成 derivative work**。GPL copyleft 觸發於「衍生/連結」，不是「共存」。**你的 BSD/MIT 程式授權不受影響。** glibc 你是動態連結（LGPL）→ 教科書級 OK。
- **你的實際義務（很輕）**：
  1. **別刪 image 裡的授權檔**（發行版放在 `/usr/share/doc/*/copyright`）→ attribution 即達成
  2. GPL/LGPL 的 source 可取得：因你裝的是**未修改的官方發行版套件**，source 在 distro repo 即有；**把 base image 版本 pin 死**（已做）讓 source 定位得到
  3. 別宣稱整個 image 是「你的、用你的授權」
- **唯一禁區**：拿 GPL 程式**改了原始碼卻只發 binary 不附 source**——你沒在做。
- base 檢查：MS devcontainers base 是**開源/MIT image 定義跑在 Ubuntu 上、無限制性 EULA**（要小心的是 MS 的 *Windows*/*SQL Server* image 才有 EULA）。GHC=BSD-3，node/nvm=MIT。
- 合規模型差異：VSIX 包少數元件 → 手列 ThirdPartyNotices；docker image 含數百套件 → **靠官方發行版可再發佈 + 保留授權檔 + base 版本可定位 source**，不必逐套件手列。

> ⚠️ 一般性說明，非正式法律意見。對外商用發佈、或 image 內加了帶 EULA 的東西（某些商用 SDK、Oracle JDK）再個別 check。

---

## 7. 總結判斷

> native 路線實質在 **作法 A（每平台 VSIX）vs 作法 B（動態下載）** 之間取捨：
> - **A**：離線可用、版本原子綁定、最穩；代價是發 N 份 VSIX、VSIX 肥。
> - **B**：只發一份、初始小；但**正是 rust-analyzer 因 proxy/離線/rate-limit 痛點而放棄的模式**。
>
> **若使用者多在受限網路 → 選 A**（end-user 本機幾乎不可能事先有 gcl，B 的下載失敗就是直接不能用）。

不論 A 或 B：**它們只解決「打包與交付」。** per-platform 產出 Haskell server（§4.1）+ macOS/Windows 簽章（§5）這個核心成本，native 路線無論如何都得付。GCL 的處境雖比一般 Haskell 好（無 TH、無外部 dylib、有 flake 地基），**但 §0 的結論不變：連最好的局都難**，所以凡可省略、會新增 hazard 的（lipo、事後 strip）一律砍掉，能折進 build 的（link-time flags）才做。

對比之下，**z3 在 native 是「多一個 per-platform binary」；在 docker 只是「Dockerfile 加一行」**。若確定要接 z3，它往 docker 加分；若「不要求裝 Docker」的價值夠高，就在 A / B 間依目標使用者的網路環境二選一。
