# gcl-vscode UI 自動化測試：用 Playwright 驅動 VS Code

這份文件記錄 2026-12 在 dev container（Ubuntu 24.04、arm64）上的做法：用 Playwright 啟動一個真的 VS Code，載入 gcl-vscode 和真的 `gcl` server，像使用者一樣開檔、點 panel、存檔，再從畫面、檔案和 LSP trace 檢查結果。

測試程式沒有放進 repo。本文附上一份可以直接執行的最小版本：`lib.cjs`、`smoke.cjs` 和 `build.sh`。2026-12-18 照本文從空目錄做過一遍，smoke test 通過。

使用的版本：VS Code 1.149.0、playwright-core 1.66.0、@vscode/test-electron 3.1.0、Node 24。文中的 selector（例如 `.tab .label-name`）屬於 VS Code 內部的 DOM，換版本可能失效。

---

## 0. 什麼時候用

- repo 裡的 `pnpm run test:node` 把 vscode API mock 掉了，測不到 VS Code 本身的行為，例如 editor group、focus、webview，以及 document 事件的順序。這些要用本文的做法。
- 實際用過的例子：[PR #262](https://github.com/scmlab/gcl-all/pull/262) 的幾個情境（panel 上的操作落到別的檔案、已關閉檔案的結果晚到）、secondary side bar 的改版、[#191](https://github.com/scmlab/gcl-all/issues/191)（keybinding）和 [#192](https://github.com/scmlab/gcl-all/issues/192)（沒開資料夾）。做法都是同一個場景在 main 和 PR 的 build 上各跑一次，比對結果。
- 如果只關心 server 的行為（PO 內容、refine 的結果），直接透過 stdio 跟 `gcl` 講 LSP 會快很多：一次 load 約 0.6 秒，而這裡一個場景要 10–25 秒。

## 1. 安裝系統套件

VS Code 是 Electron 程式。container 裡沒有螢幕，要靠 Xvfb 提供虛擬的 X display：

```bash
sudo apt-get update
sudo apt-get install -y xvfb xauth dbus-x11 libgtk-3-0t64 libnss3 libgbm1 \
  libasound2t64 libxkbfile1 libsecret-1-0 fonts-dejavu-core
```

注意事項：

- 這是 Ubuntu 24.04 的套件名稱。較舊的版本沒有 `t64` 後綴，要改成 `libgtk-3-0` 和 `libasound2`。
- 明確列出 `dbus-x11`，apt 才不會為了 dbus 順便裝進 systemd。
- container rebuild 之後這些套件會消失，要重裝。
- 只在 Linux 上試過。macOS 和 Windows 不需要 Xvfb，其他步驟沒有驗證過。

## 2. 建立測試目錄

在 repo 裡開一個不會被 commit 的目錄：

```bash
cd gcl-all        # repo 的根目錄
grep -qx '/work/' .git/info/exclude || echo '/work/' >> .git/info/exclude
mkdir -p work/e2e && cd work/e2e
npm init -y
npm install playwright-core@1.66.0 @vscode/test-electron@3.1.0
```

接著把第 5 節的 `lib.cjs`、`smoke.cjs`、`build.sh` 存進這個目錄，再執行 `chmod +x build.sh`。

- `.git/info/exclude` 的作用跟 `.gitignore` 一樣，但只對自己的 clone 有效，本身也不會被 commit。
- `playwright-core` 不會下載瀏覽器。這裡只用它的 `_electron` 來啟動 VS Code。
- `@vscode/test-electron` 負責下載指定版本的 VS Code。第一次執行時，`lib.cjs` 會自動把 VS Code 下載到 `.vscode-test/`：下載約 360 MB，解開後約 1 GB。

## 3. 準備 server 和 extension

**server**：預設用 `~/.local/bin/gcl`，也就是 dev container 內建的版本，或在 `gcl/` 跑過 `stack install` 之後的版本。要用別的 binary 時，設定環境變數 `GCL_PATH`。

**extension** 有兩種準備方式：

- **從 git ref 建（推薦）。**不會動到 working tree，也能同時保留好幾個版本互相比對：

  ```bash
  ./build.sh main origin/main     # 如果 scmlab/gcl-all 是你的 upstream，就用 upstream/main
  ./build.sh mypr my-branch
  ```

  `build.sh` 借用 repo 裡的 `gcl-vscode/node_modules`，所以要先在 `gcl-vscode/` 跑過 `pnpm install`。某個 ref 的 dependencies 如果跟 working tree 不同，build 可能會失敗。

- **直接測 working tree。**在 `gcl-vscode/` 跑 `pnpm run compile`，再把 extension 目錄的路徑當成 build 名稱傳進去，例如 `node smoke.cjs ../../gcl-vscode`。

## 4. 執行

```bash
xvfb-run -a -s "-screen 0 1600x1000x24" node smoke.cjs main
```

第一次執行會先下載 VS Code，在這台機器上總共約 80 秒；之後每次約 20 秒。成功時，最後的輸出是這樣：

```
didOpen a.gcl v1
load a.gcl v1
gcl/reduce a.gcl
update a.gcl
didChange a.gcl v2
update a.gcl
{
  panelShowsA: true,
  proofButton: true,
  reduce: true,
  proofBlock: true
}
PASS
```

前六行是 `timeline(ctx)`：開檔、第一次 load、點 redex、點 Proof 造成的 didChange。`update` 是 `loadDocumentVersion` 為 null 的 `gcl/update`，不是 load。

截圖、測試用的 workspace 和 VS Code 的 log 都在 `runs/smoke-main/`。LSP trace 是 `runs/smoke-main/user-data/logs/*/window1/exthost/output_logging_*/` 底下的 `GCL LSP Server.log`。

`-s "-screen 0 1600x1000x24"` 是虛擬螢幕的大小。VS Code 的視窗會開成 1440x900，截圖也是這個大小。

## 5. 程式碼

### `lib.cjs`

```js
// lib.cjs：用 Playwright 驅動真的 VS Code，測 gcl-vscode。
const fs = require("fs");
const os = require("os");
const path = require("path");
const { _electron } = require("playwright-core");
const { downloadAndUnzipVSCode } = require("@vscode/test-electron");

const ROOT = __dirname;
const VSCODE_VERSION = "1.149.0";
const GCL_PATH = process.env.GCL_PATH || path.join(os.homedir(), ".local/bin/gcl");
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

// build.sh 產生的 builds/<name>/gcl-vscode；不是 build 名稱時，當成 extension 目錄的路徑。
function extensionDir(build) {
  const built = path.join(ROOT, "builds", build, "gcl-vscode");
  return fs.existsSync(built) ? built : path.resolve(build);
}

function userSettings(extra) {
  return {
    "workbench.startupEditor": "none",
    "workbench.tips.enabled": false,
    "workbench.enableExperiments": false,
    "workbench.secondarySideBar.defaultVisibility": "hidden",
    // 不用 preview tab，否則下一個開的檔案會取代它。
    "workbench.editor.enablePreview": false,
    "window.restoreWindows": "none",
    "telemetry.telemetryLevel": "off",
    "update.mode": "none",
    "extensions.autoUpdate": false,
    "extensions.autoCheckUpdates": false,
    "security.workspace.trust.enabled": false,
    "chat.disableAIFeatures": true,
    "git.openRepositoryInParentFolders": "never",
    "git.autofetch": false,
    "gcl-vscode.gclPath": GCL_PATH,
    // 判斷 server 做完了沒有，要靠這份 trace（目前的預設值就是 verbose）。
    "gcl-vscode.trace.server": "verbose",
    ...extra,
  };
}

let vscodePath;

// 每個 run 都用全新的 workspace、user-data 和 extensions 目錄，放在 runs/<name>/。
async function launch(name, build, { files, open = [], settings = {} }) {
  const run = path.join(ROOT, "runs", name);
  fs.rmSync(run, { recursive: true, force: true });
  const ws = path.join(run, "ws");
  const userData = path.join(run, "user-data");
  const exts = path.join(run, "extensions");
  for (const d of [ws, path.join(userData, "User"), exts]) fs.mkdirSync(d, { recursive: true });
  for (const [file, text] of Object.entries(files)) fs.writeFileSync(path.join(ws, file), text);
  fs.writeFileSync(
    path.join(userData, "User/settings.json"),
    JSON.stringify(userSettings(settings), null, 2),
  );
  // 第一次會下載 VS Code 到 .vscode-test/，之後直接沿用。
  vscodePath ??= await downloadAndUnzipVSCode({
    version: VSCODE_VERSION,
    cachePath: path.join(ROOT, ".vscode-test"),
  });
  const app = await _electron.launch({
    executablePath: vscodePath,
    args: [
      "--no-sandbox",
      "--disable-gpu",
      "--disable-dev-shm-usage",
      "--skip-welcome",
      "--skip-release-notes",
      "--disable-workspace-trust",
      "--disable-telemetry",
      `--user-data-dir=${userData}`,
      `--extensions-dir=${exts}`,
      `--extensionDevelopmentPath=${extensionDir(build)}`,
      ws,
      ...open.map((f) => path.join(ws, f)),
    ],
    timeout: 60_000,
  });
  const win = await app.firstWindow();
  await win.waitForSelector(".monaco-workbench", { timeout: 60_000 });
  return { run, ws, userData, app, win, shots: 0 };
}

async function close(ctx) {
  await Promise.race([ctx.app.close(), sleep(15_000)]);
  try {
    ctx.app.process().kill("SIGKILL");
  } catch {}
}

async function shot(ctx, label) {
  const file = path.join(ctx.run, `${String(++ctx.shots).padStart(2, "0")}-${label}.png`);
  await ctx.win.screenshot({ path: file });
  return file;
}

async function waitFor(fn, what, timeout = 30_000) {
  const end = Date.now() + timeout;
  for (;;) {
    const v = await fn();
    if (v) return v;
    if (Date.now() > end) throw new Error(`timed out waiting for ${what}`);
    await sleep(200);
  }
}

const read = (ctx, file) => fs.readFileSync(path.join(ctx.ws, file), "utf8");
const base = (p) => (p ? path.basename(p.replace(/^file:\/\//, "")) : p);

// ---- LSP trace ----
// gcl-vscode 把 client 和 server 之間的每則訊息寫進
// user-data/logs/<時間>/window1/exthost/output_logging_<時間>/<n>-GCL LSP Server.log。

function findFile(dir, pred) {
  if (!fs.existsSync(dir)) return null;
  for (const e of fs.readdirSync(dir, { withFileTypes: true })) {
    const p = path.join(dir, e.name);
    if (e.isDirectory()) {
      const r = findFile(p, pred);
      if (r) return r;
    } else if (pred(p)) return p;
  }
  return null;
}

// 從 start 開始的第一個完整 JSON 值。同一段 log 裡，JSON 後面可能還接著
// "[Info - ...]" 之類的行，所以要用括號配對切出來，不能整段丟給 JSON.parse。
function firstJson(text, start) {
  const i = text.slice(start).search(/[[{]/);
  if (i < 0) return null;
  let depth = 0;
  let inString = false;
  for (let j = start + i; j < text.length; j++) {
    const c = text[j];
    if (inString) {
      if (c === "\\") j++;
      else if (c === '"') inString = false;
    } else if (c === '"') inString = true;
    else if (c === "{" || c === "[") depth++;
    else if (c === "}" || c === "]") {
      if (--depth === 0) return text.slice(start + i, j + 1);
    }
  }
  return null; // 還沒寫完
}

// 每則訊息：{ time, dir: "Sending" | "Received", kind, method, params }
function trace(ctx) {
  const file = findFile(path.join(ctx.userData, "logs"), (p) =>
    p.endsWith("GCL LSP Server.log"),
  );
  if (!file) return [];
  const out = [];
  for (const b of fs.readFileSync(file, "utf8").split(/\n(?=\[Trace - )/)) {
    const m =
      /^\[Trace - ([^\]]+)\] (Sending|Received) (notification|request|response) '([^']+)'/.exec(b);
    if (!m) continue;
    let params = null;
    const at = b.search(/\n(Params|Result): /);
    if (at >= 0) {
      try {
        params = JSON.parse(firstJson(b, b.indexOf(":", at + 1) + 1));
      } catch {}
    }
    out.push({ time: m[1], dir: m[2], kind: m[3], method: m[4].replace(/ - \(\d+\)$/, ""), params });
  }
  return out;
}

// 整理成一行一行的事件，例如 "didOpen a.gcl v1"、"load a.gcl v1"、"gcl/reduce a.gcl"。
function timeline(ctx) {
  return trace(ctx).flatMap((e) => {
    const td = e.params?.textDocument;
    if (e.method === "textDocument/didOpen") return [`didOpen ${base(td?.uri)} v${td?.version}`];
    if (e.method === "textDocument/didChange") return [`didChange ${base(td?.uri)} v${td?.version}`];
    if (e.method === "textDocument/didClose") return [`didClose ${base(td?.uri)}`];
    if (e.method === "gcl/update") {
      const v = e.params?.loadDocumentVersion;
      const f = base(e.params?.filePath);
      return [v == null ? `update ${f}` : `load ${f} v${v}`];
    }
    if (e.kind === "request" && e.dir === "Sending" && e.method.startsWith("gcl/"))
      return [`${e.method} ${base(e.params?.filePath)}`];
    return [];
  });
}

// file 每次完整 load 的 document version：gcl/update，而且 loadDocumentVersion 不是 null。
function loads(ctx, file) {
  return trace(ctx)
    .filter(
      (e) =>
        e.method === "gcl/update" &&
        base(e.params?.filePath) === file &&
        e.params.loadDocumentVersion != null,
    )
    .map((e) => e.params.loadDocumentVersion);
}

async function waitForLoads(ctx, file, n) {
  await waitFor(() => loads(ctx, file).length >= n, `${n} load(s) of ${file}`);
  await sleep(500); // 讓 extension 把結果畫出來
}

// client 送出的某種 request 的 params，例如 requests(ctx, "gcl/reduce")。
function requests(ctx, method) {
  return trace(ctx)
    .filter((e) => e.kind === "request" && e.dir === "Sending" && e.method === method)
    .map((e) => e.params);
}

// ---- workbench ----

async function palette(ctx, command) {
  await ctx.win.keyboard.press("F1");
  await ctx.win.waitForSelector(".quick-input-widget", { state: "visible" });
  await ctx.win.keyboard.type(command);
  await sleep(500);
  await ctx.win.keyboard.press("Enter");
  await sleep(800);
}

async function quickOpen(ctx, file) {
  await ctx.win.keyboard.press("Control+P");
  await ctx.win.waitForSelector(".quick-input-widget", { state: "visible" });
  await ctx.win.keyboard.type(file);
  await sleep(700);
  await ctx.win.keyboard.press("Enter");
  await sleep(1000);
}

async function clickTab(ctx, file) {
  await ctx.win
    .locator(".tab", { has: ctx.win.locator(".label-name", { hasText: file }) })
    .first()
    .click();
  await sleep(300);
}

// 先點 file 的 tab，讓 focus 確定回到 editor，再按 Ctrl+S。剛在 panel 點過東西時，
// extension 可能正在重畫 panel、搬動 focus，這時直接按鍵，按鍵可能會不見。
async function save(ctx, file) {
  await clickTab(ctx, file);
  await ctx.win.keyboard.press("Control+S");
  await sleep(500);
}

// 每個 editor group 的 tab，以及其中的 active tab。
async function groups(ctx) {
  return ctx.win.$$eval(".editor-group-container", (gs) =>
    gs.map((g) => ({
      tabs: [...g.querySelectorAll(".tab .label-name")].map((e) => e.textContent),
      active: g.querySelector(".tab.active .label-name")?.textContent ?? null,
    })),
  );
}

async function toasts(ctx) {
  return ctx.win.$$eval(".notification-list-item-message", (els) =>
    els.map((e) => e.textContent.trim()),
  );
}

// ---- GCL panel ----
// panel 是 webview，內容包在好幾層 iframe 裡，用 ctx.win.$(...) 找不到；
// 要在 ctx.win.frames() 裡找出有 GCL 內容的那一個。

const GCL_CONTENT = ".proof, .gcl-redex, .section";

async function panelFrame(ctx) {
  return waitFor(
    async () => {
      for (const f of ctx.win.frames()) {
        try {
          if (await f.evaluate((sel) => !!document.querySelector(sel), GCL_CONTENT)) return f;
        } catch {}
      }
      return null;
    },
    "the GCL panel frame",
    10_000,
  );
}

// panel 顯示的是哪個檔案、全部文字，以及 Proof 按鈕。
async function panelInfo(ctx) {
  const f = await panelFrame(ctx);
  return f.evaluate(() => ({
    filePath: document.body.dataset.filePath ?? null,
    text: document.body.innerText.replace(/\s+/g, " "),
    proofs: [...document.querySelectorAll(".proof")].map((b) => ({
      pred: b.dataset.pred,
      disabled: b.disabled,
    })),
  }));
}

async function clickInPanel(ctx, selector) {
  const f = await panelFrame(ctx);
  await f.locator(selector).first().click();
}

// GCL 頁面是否顯示在畫面上，editor group 裡的 panel 和 side bar 的 view 都適用：
// 看包住它的最外層 workbench iframe 是否 visible。被別的 tab 蓋住的 webview 會被隱藏或移除。
async function panelVisible(ctx) {
  for (const f of ctx.win.frames()) {
    let has = false;
    try {
      has = await f.evaluate((sel) => !!document.querySelector(sel), GCL_CONTENT);
    } catch {}
    if (!has) continue;
    let top = f;
    while (top.parentFrame() && top.parentFrame() !== ctx.win.mainFrame()) top = top.parentFrame();
    return (await top.frameElement()).isVisible();
  }
  return false;
}

module.exports = {
  sleep, launch, close, shot, waitFor, read, base,
  trace, timeline, loads, waitForLoads, requests,
  palette, quickOpen, clickTab, save, groups, toasts,
  panelFrame, panelInfo, clickInPanel, panelVisible,
};
```

### `smoke.cjs`

```js
// smoke.cjs：開 a.gcl → 等 load → 點 redex → 點 Proof → 存檔，檢查每一步的結果。
// 用法：xvfb-run -a -s "-screen 0 1600x1000x24" node smoke.cjs [build 名稱或 extension 目錄]
const path = require("path");
const L = require("./lib.cjs");

// 一個 PO：x > 0 ∧ y > 0 ∧ z > 0 ⇒ Cube x + Cube y ≠ Cube z。
// SMT 會跑滿 2 秒的 timeout，所以 panel 上會有 Proof 按鈕。
// 第一個 redex 是 Cube x，點一下就展開成 x * x * x。
// （如果把 skip 換成 z := z，PO 外面會多一層 [ z \ z ]，第一下點到的就變成這個 substitution。）
const A = `{:
  Cube : Int -> Int
  Cube t = t * t * t
:}

var x, y, z : Int

{ x > 0 ∧ y > 0 ∧ z > 0 }
skip
{ Cube x + Cube y ≠ Cube z }
`;

async function main(build) {
  // 每個 build 各自一個 runs/smoke-<build>/，比較兩個 build 時不會互相覆蓋。
  const ctx = await L.launch(`smoke-${path.basename(build)}`, build, {
    files: { "a.gcl": A },
    open: ["a.gcl"],
  });
  const checks = {};
  try {
    await L.waitForLoads(ctx, "a.gcl", 1);
    const loaded = await L.panelInfo(ctx);
    checks.panelShowsA = !!loaded.filePath?.endsWith("a.gcl") && loaded.text.includes("Cube x");
    checks.proofButton = loaded.proofs.length === 1 && !loaded.proofs[0].disabled;
    await L.shot(ctx, "loaded");

    await L.clickInPanel(ctx, ".gcl-redex");
    await L.waitFor(
      async () => (await L.panelInfo(ctx)).text.includes("x * x * x"),
      "the reduced PO",
      10_000,
    );
    checks.reduce = L.requests(ctx, "gcl/reduce").map((p) => L.base(p.filePath)).join() === "a.gcl";
    await L.shot(ctx, "reduced");

    await L.clickInPanel(ctx, ".proof");
    // Proof 會在 editor 裡插入 {-# ... #-}，但這是非同步的。等 trace 裡出現這次編輯的
    // didChange 再存檔；太早存的話，存到的是插入前的內容。
    await L.waitFor(
      () => L.timeline(ctx).some((line) => line.startsWith("didChange a.gcl")),
      "the proof edit",
      10_000,
    );
    await L.save(ctx, "a.gcl");
    await L.waitFor(() => L.read(ctx, "a.gcl").includes("{-#"), "the proof block on disk", 10_000);
    checks.proofBlock = (L.read(ctx, "a.gcl").match(/\{-#/g) || []).length === 1;
    await L.shot(ctx, "proof");

    console.log(L.timeline(ctx).join("\n"));
  } finally {
    await L.close(ctx);
  }
  console.log(checks);
  const ok = Object.values(checks).length === 4 && Object.values(checks).every(Boolean);
  console.log(ok ? "PASS" : "FAIL");
  process.exitCode = ok ? 0 : 1;
}

main(process.argv[2] || "main").catch((e) => {
  console.error(e);
  process.exitCode = 1;
});
```

### `build.sh`

```sh
#!/bin/sh
# 從 git ref 建 extension 到 builds/<name>/gcl-vscode，不動 working tree。
#   ./build.sh main origin/main
#   ./build.sh mypr my-branch
# 測試目錄不在 repo 裡時，用 REPO 指定 repo 的位置：REPO=~/gcl-all ./build.sh main origin/main
set -e
name=$1; ref=$2
if [ -z "$name" ] || [ -z "$ref" ]; then echo "usage: $0 <name> <ref>" >&2; exit 1; fi
here=$(cd "$(dirname "$0")" && pwd)
repo=${REPO:-$(git -C "$here" rev-parse --show-toplevel)}
d="$here/builds/$name"
rm -rf "$d"; mkdir -p "$d"
git -C "$repo" archive "$ref" gcl-vscode | tar -x -C "$d"
# 借用 repo 裡已經 pnpm install 過的 node_modules。
ln -s "$repo/gcl-vscode/node_modules" "$d/gcl-vscode/node_modules"
(cd "$d/gcl-vscode" && node esbuild.cjs --prod)
echo "$name: $(git -C "$repo" rev-parse --short "$ref") -> $d/gcl-vscode"
```

## 6. 寫新場景的要點

- **每個場景都從全新的 profile 開始。**`launch` 會清掉 `runs/<name>/`，重建 workspace、user-data 和 extensions 目錄，場景之間不會互相影響。
- **用條件等待，不要用固定的 sleep 猜。**等 server 用 `waitForLoads`，等畫面用 `waitFor` 檢查預期的狀態。固定的 sleep 只用在 UI 需要一點時間反應、又沒有東西可以等的地方，例如 `palette` 和 `quickOpen`。
- **load 只算 `loadDocumentVersion` 不是 null 的 `gcl/update`。**每次 didChange 和每次 `gcl/reduce` 之後，server 也會送一個 `loadDocumentVersion` 為 null 的 `gcl/update`，那不是 load。
- **點 redex 之前先確認點到的是哪一個。**`.gcl-redex` 會巢狀出現，`.first()` 拿到的是最外層的那個。例如 PO 外面有 `[ z \ z ]` 這種 substitution 時，第一下點到的是 substitution。可以先印出每個 `.gcl-redex` 的 `data-redex` 和文字來確認。
- **比較兩個版本：**同一個場景在兩個 build 上各跑一次，例如 `node smoke.cjs main` 和 `node smoke.cjs mypr`（結果分別在 `runs/smoke-main/` 和 `runs/smoke-mypr/`），再比較檢查結果和 `timeline(ctx)`。`timeline` 把 LSP trace 整理成一行一行的事件，最容易看出兩個 build 的行為差在哪裡。
- **需要 Proof 按鈕時：**PO 的 SMT 結果是 timeout 或 unknown 才會有 Proof 按鈕。`Cube x + Cube y ≠ Cube z` 會跑滿 2 秒的 SMT timeout，也剛好留下一段「load 還沒結束」的時間，可以用來測 load 途中關檔之類的情況。
- **截圖要親眼看。**layout 的問題（panel 在哪個 group、有沒有被蓋住）看截圖最快。程式裡可以用 `panelVisible(ctx)` 判斷 GCL 頁面有沒有顯示在畫面上。

## 7. 踩過的坑

- **點 panel 要瞬間按放。**Playwright 的 `click()` 預設就是如此。按住 60 ms 以上時，第一次點 panel 有時不會送出任何訊息；按住 250 ms 以上則一定不會。原因不明，可能是測試環境造成的。
- **點了 panel 之後，不要馬上檢查結果或按鍵盤。**extension 處理點擊是非同步的：點 Proof 之後，它會插入 proof block、重畫 panel，再把 focus 移回 editor。
  - 太早存檔，存到的是插入之前的內容。
  - 在這段期間按鍵，按鍵可能整個不見。我們遇過 Ctrl+K S 被吞掉、檔案沒存，trace 裡也沒有任何打字的痕跡。
  - 做法：先等結果出現，例如 trace 裡的 didChange 或畫面上的變化；再點 editor 的 tab，讓 focus 確定回到 editor，然後才按鍵。`lib.cjs` 的 `save(ctx, file)` 就是這樣做的。
- **`builds/<name>` 不是 git checkout。**在裡面跑 `git rev-parse HEAD`，得到的是外層 repo 的 HEAD。不確定某個 build 是哪個 commit 時就重建；`build.sh` 會印出 short sha。
- **`--prod` 會把區域變數改名。**在 bundle 裡 grep 變數名找不到東西。要確認兩個 build 是否相同，比對 `out/extension.js` 的 hash。
- **Quick Open 加 Ctrl+Enter「開在旁邊」時，**檔案實際落在哪個 group 跟預期不同。需要兩個 group 時，先用 palette 執行 "View: Split Editor Down"，再用 Quick Open 開檔。
- **palette 打 "Git: Open Changes" 沒有反應。**要開 diff，改點 Source Control view 裡的檔案（`.scm-view .monaco-list-row`）。
- **重開內容沒變的檔案時，document version 不會回到 1。**VS Code 會沿用舊的 version；只有檔案在磁碟上被改過，或關掉 `files.restoreUndoStack` 時，才會從 1 開始。
- **關檔的事件順序：**close 比 active editor 的改變先到。用 Ctrl+W 關掉目前的檔案時，順序是 active 變成 none → close → active 變成下一個檔案。如果有 extension 用 `openTextDocument` 開過那個檔案，close 會延遲約 3 分鐘才到。

## 8. 其他技巧

- **看 extension 有沒有 activate、被哪個事件 activate：**看 `runs/<name>/user-data/logs/*/window1/exthost/exthost.log` 裡的 `_doActivateExtension scmlab.gcl-vscode, startup: false, activationEvent: '…'`。
- **keybinding 的 chord：**按下第一個鍵之後，status bar 會顯示 "(Ctrl+C) was pressed. Waiting for second key of chord..."。
- **讀剪貼簿：**`await ctx.app.evaluate(({ clipboard }) => clipboard.readText())`。
- **只改 manifest：**要測 `package.json` 的 keybindings 或 activationEvents 時，可以 `cp -a builds/main builds/main-x`，只改 `builds/main-x/gcl-vscode/package.json`，bundle 不用重建。
- **錄影：**`_electron.launch` 加上 `recordVideo: { dir, size: { width: 1440, height: 900 } }`，app 關閉之後會寫出 webm。需要 Playwright 自己的 ffmpeg：`node node_modules/playwright-core/cli.js install ffmpeg`。它只能輸出 VP9 的 webm。container 裡沒有中文字型，要加中文字幕得先裝字型。
- **常用的 selector：**editor group `.editor-group-container`、tab `.tab .label-name`、active tab `.tab.active .label-name`、通知 `.notification-list-item-message`、palette `.quick-input-widget`。
