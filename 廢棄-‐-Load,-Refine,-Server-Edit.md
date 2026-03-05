# 本文已廢棄

GCL "load" 的時候會想把
```
?
```
取代成
```
[!
!]
```

Server 真正想處理的 source 是取代後的樣子  
使用者即便當初直接輸入 `[! !]` 在 source 中再 load 也是沒問題的

## Load 的處理方法

曾經 load 有這樣的問題, 流程是:  
client 發動 load
server 收到後, handler parse VFS 讀出來的 source  
發現有 "?" (SpecQM), 於是對 client 發出 edit request  
在 edit request 的 callback 中會被告知成功失敗  
但即便被告知成功  
此時從 VFS 中也讀不出新的被 edit 過的 source  
因為能更新 VFS 的 didChange 還 queue 著 (見 [[LSP: spec and implementation]])

---

於是曾經的解法 1:  
https://github.com/scmlab/gcl-all/commit/3714e228c7cb965646075320c214131aa9c76fe9  
在 edit request 的 callback 中看到成功, 就設立 `didChangeShouldReload` flag
然後在 didChange 的 handler 中如果看到這個 flag  
則代表有 load 修改過正等待著新的 source  
於是便會在此用新的 source 來 load  
這個解法的問題是: load handler 一段, edit request callback 一段, 比較無關中立的 didChange 又一段  
需要在 state 中修改 flag

---

另一個解法 2:
在 edit request 的 callback 中看到成功, 就在 server 端自己算一遍新的 source  
用這個 source 來繼續 load
這個作法需要多一段模擬編輯的邏輯  
並且要注意編輯 request 的語意

還沒想通的問題: 用模擬出來的結果 load 之後, 等下 handler 結束後還會收一次 didChange, 會不會又改座標?  
可能要像 refine 一樣 +1 ? 就安全了嗎?

---

後來想到解法 3:  
load handler 不送 edit request  
而是順著 load request 的 response 中把 edit 們回傳給 client  
Client 發現需要編輯, 就嘗試 apply  
如果 apply 成功, client side library 會自動先送 didChange  
在成功後再發送一次 load request 就好
這時 server 就可以從 VFS 中讀到新的 source

問題: 這個作法可以解決 load, 但 refine 可能不行.  
因為對 load 來說, 不管 `?` 怎麼變成 `[! !]` 的, 甚至是使用者直接輸入 `[! !]` 應該都沒問題.  
load 不需要變成 `[! !]` 之前的 state.  

但是 refine 如果也要 return edit 再 refine 一次的話,
要帶哪些資訊才足以打第二次 request 呢?

---
解法 4:  
類似解法 2, 由 server 發送 edit request, 但是是 custom 的 method, 讓 response 帶 edit 過的 source 回來.

一樣要處理 didChange.

## 結論

現在改為採用解法 3.

由 client side 發動
- 比較容易理解 (不用考慮 flag / 重複修改座標)
- 要確保 message 順序也容易
- 比較容易處理 conflict

另外的改動是: 除了 ctrl-C + ctrl-L 會 load, 原本 server side 在收到 didOpen didSave 也會呼叫 load.  
現在改成全部由 client side 發動 load.

```mermaid
sequenceDiagram
      participant C as Client (VSCode)
      participant S as Server (GCL LSP)

      C->>+S: gcl/reload { filePath }
      S->>S: parse source, found "?" holes
      S-->>-C: { status: "needsEdit", edits }

      C->>C: vscode.workspace.applyEdit()
      C->>S: textDocument/didChange
      S->>S: update VFS
      C->>C: sleep 260ms

      C->>+S: gcl/reload { filePath }
      S->>S: parse source, success
      S-->>C: gcl/update notification
      S-->>-C: { status: "done" }
```

## 需要想清楚的

原本的 server 在 request 還沒結束時就發 edit request, 能確保 edit response 先回來, 還是 onDidChange 先送來嗎?

如果 edit response 先回來, load 完, 是不是要防止 onDidChange 二次轉換座標?

如果 onDidChange 先回來, 立 flag 的作法是否就不行了?

會不會 deadlock ?

如果前端使用者剛好瞬間改了檔案呢? edit 會成功嗎?

(還有沒察覺的問題嗎?)

但是除非 refine 想到可以兩階段的作法, 不然這些都還是要弄清楚.

另外的問題: 開啟和儲存時要 load 嗎? 要能儲存有 "?" 的嗎? 要能開啟有 "?" 的嗎?

## 結論之後

實作方案 2 遇到的問題.

採用方案 2, 也就是傳回 edits 讓 client apply 的理由是: 讓 source 都由 client 修改, client 發送 vfs 更新, client 觸發 server 再 load 新 source. 容易確認訊息順序.

相對應的修改是: server 不能在 did open 的 server handler 來 load, 因為那是 notification, 不會收 response.

所以想在 client 的 onDidOpen 呼叫 load().

但是光這樣不夠.

因為預先開好的檔案的 onDidOpen 會在 extension 來得及收之前就發生. 雖然 server 神奇地可能會收到, 但 client 可能不會收到. 所以 client 除了監聽之外還是要自己掃一遍.

https://github.com/microsoft/vscode/issues/1203#issuecomment-164408182

但是 client 的 textDocument/semanticTokens/full request 會很早來, 這時還沒有 load. 如果這樣恐怕要忽視這個錯誤.

雖然我在 client 啟動前就加上了 open 的 listener, 在裡面送 load, 但還是趕不上 semanticTokens.

load 完成還要再提醒 trigger semanticTokens, 不然字的顏色不對.

---

## Refine 與 onDidChange

研究原本的 Refine 如何和 onDidChange 協作

為什麼要協作? 因為 onDidChange 會用 client 送來的 changes 調整 server state.

但是 refine 已經自己用新的 source partially load 了 server state, 應該要避免隨後而來的 onDidChange 對它重複作調整.

怎麼避免呢? 看 version.



---

## vscode-languageclient 收到 server 對 version N 的 edit request, 能否確保對 workspace applyEdit 的版本也是 version N?

server 可以對 client 發送 `workspace/applyEdit` request:  
https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#workspace_applyEdit

在 request 中的 `TextDocumentEdit` 可以指定 version:  
https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#textDocumentEdit  
https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#optionalVersionedTextDocumentIdentifier

注意這邊的註解: The number doesn't need to be consecutive.


看 LSP client 的 code 怎麼處理 server 端送來的 edits: `doHandleApplyWorkspaceEdit`  
https://github.com/microsoft/vscode-languageserver-node/blob/d85f305752dd88e0607206ca70baf7bf76ae6f79/client/src/common/client.ts#L2214-L2243

可以注意到從 check version 到真正 edit 之間並沒有 lock, 也沒有機會對 Workspace.applyEdit 傳送 target version.

Language client 收到 applyEdit 後 request 後對 document model 操作:
- 編輯前檢查版本不符合
  - 失敗 (提示就算了)
- 編輯前檢查版本符合
  - 檢查到編輯中間沒有別人改
    - 成功 (大部分應該是這個 happy path)
    - 失敗 (計算出的編輯有誤才會這樣)
  - 檢查到編輯中間有別人改
    - 失敗 (提示就算了)
    - 成功 (但這時內容變成什麼樣子??)


版本號會增加, 但不保證連續.  
https://github.com/microsoft/language-server-protocol/blob/1291ed793f5ba4f9bb7ee50e4565034a7d9ec99c/_specifications/lsp/3.17/types/versionedTextDocumentIdentifier.md?plain=1#L10
```
	 * The version number of a document will increase after each change,
	 * including undo/redo. The number doesn't need to be consecutive.
```

LSP spec 和 client 實作都沒有保證如果編輯成功的話, applyEdit 的 response 和 didChange 的 notification 哪個會先送出.


## 版本資訊

LSP 的 `workspace/applyEdit` request 可以帶版本.

vscode-languageclient 會在 apply 前檢查一下版本, 然後 apply.

`workspace/applyEdit` 的 response body 沒有帶版本, 但是因為和 request 成對, 所以可以知道版本.

`textDocument/didChange` notification 會帶修改後的版本. 不保證連號.

## 對於自訂的 gcl load request, client 是否在發送前會幫我們先 sync ?

spec 似乎沒有保證?

說不定需要自己檢查/確定?

或者不管我們就是用 server 有的那版來 load.

##

以 didOpen 和 didChange 的版本來看
```
v1

v10
                            10
    load ->

     <- workspace/applyEdit : v10 和一些 edits

   vscode client 檢查是 v10
   happy path 沒人同時修改

     didChange to v20 ->
     applyEdit v10 成功 ->
     (這兩個順序不明)     

v20

```

推理: 下一個 didChange 就是我們想要的 didChange 嗎?

如果我在 server 端 load 時讀到的 VFS 是 v10  
而我送去 client 時, 如果 client 是版本符合的能 edit 的 v10  
則 server queue 裡必然沒有塞著 edit (有的話 client 不可能還停在 v10)

VS Code client library 檢查完 v10  
修改下去成功且 "假設" 檢查到修改之間沒有別人修改  
那下一個塞進 queue 的 didChange 就會是我們想要的對 v10 的修改  
不管它是 version 多少 (因為不見得連號)

所以我們可以在 server edit 後的下一個 didChange 中讀取 VFS  
將此時的檔案內容記住  

我們等待 "對的 didChange" 和 "edit結果通知"
兩個都要收到 不分順序
湊齊後 edit 成功則 load, 失敗就通知(應該很少)


---

Claim: Server 送出指定版本號的 `workspace/applyEdit` request, 如果 client 能成功 apply, 則 server 接下來收到的第一個 didChange 非常可能是屬於這個 edit 的.

如果在我們檢查版本號到 apply 成功之間都不會有別人改的話, 就是確定的.

改文件應該有幾個步驟(某個順序): 改內容 / 改版本號 / 送event.

我們假設在檢查版本到真正修改之間沒有人能改版本號.

Claim: Server 在收到 v10 的 didChange 後, 送出 v10 的 applyEdit 給 client, 而 client 此時檢查版本必定至少已經 v10 了.

---

從 server 的 single thread 架構來看  
即便我們的 handler 還在處理中  
client 端也會一直送 message 過來  
我們用 "handler 處理到 version N 的 didChange" 為順序  
LSP server framework 會先把 VFS update 成 version N 的樣子  
接著再呼叫我們的 handler

```
(文件變成 v10)
送出 didChange v10
                             收到 didChange v10

                             讀到 v10
                             送出 applyEdit v10
1 收到 applyEdit v10
2 檢查 document 仍是 v10
3 edit            (2 3 不是 atomic, 有點不好)
(文件變成 v20)
送出 didChange v20

```
如果 didChange v10 的下一個 didChange message 不是屬於 v10 edit 的  
那會產生矛盾: 找不到插入步驟 123 的地方

又  
(文件變成 v10)  
以及  
送出 didChange v10  
的順序應該不影響


怎樣才能讓下一個 didChange 不是我的?  
edit 要在別人後面發生  
那版本就會檢查不過



有沒有可能在 client 送出大於 version N 的 didChange notification 之後, 我在 client 端還能 check 到 document 是 version N ?
```
❯ 幫我看 gcl/vendor/vscode-languageserver-node/
  我想知道我寫 extension 時
  1. 送出 v10 的 didChange notification
  2. extension 可以檢查到 textDocument.version 仍是 v10
  這兩件事情的順序有沒有可能 2 在 1 之後仍然發生?
```

```
  VS Code 源碼證實的順序

  Renderer Process                    Extension Host Process
        │                                     │
        │  文件被修改 v10→v11                  │
        │                                     │
        │ ─── IPC 消息 ─────────────────────> │
        │                                     │
        │                           $acceptModelChanged() {
        │                               │
        │                               ├─ data.onEvents(events)
        │                               │      │
        │                               │      └─ this._versionId = e.versionId  // ← v11
        │                               │
        │                               └─ _onDidChangeDocument.fire(...)  // ← 事件觸發
        │                           }
        │                                     │
        │                                     ▼
        │                           你的 extension 收到事件
        │                           此時 textDocument.version 已經是 v11
```

看這段  
https://github.com/microsoft/vscode/blob/6e3bf5072fd9d74c54e44eeda37ba01ad09b5ee6/src/vs/workbench/api/common/extHostDocuments.ts#L187-L196

```
  完整流程

  // extHostDocuments.ts L187
  data.onEvents(events);              // ← 執行上面的代碼，_versionId 被更新

  // extHostDocuments.ts L195
  this._onDidChangeDocument.fire(...) // ← 之後才觸發事件

  結論

  是的，data.onEvents(events) 會先更新 _versionId，然後才 fire 事件。

  所以當你的 extension 收到 onDidChangeTextDocument 事件時，textDocument.version 已經是新值了。

✻ Baked for 35s

❯ 所以 line 182 的 data 的 type 是?

⏺ 從代碼來看：

  // Line 182
  const data = this._documentsAndEditors.getDocument(uri);

  data 的類型是 ExtHostDocumentData

  繼承關係：

  ExtHostDocumentData extends MirrorTextModel

  所以 data.onEvents(events) 調用的是從 MirrorTextModel 繼承來的 onEvents 方法，裡面會執行：

  this._versionId = e.versionId;
```

---
現在我們有 "下一個 didChange" 的理論在. 那實作呢?

"edit request 後, onDidChange 和 response 不知道哪個會先來"

稱為 E1 DC1 R1

如果 server 送出 E1 後, DC1 先來, R1 還沒來, 有沒有可能另一個需要捕捉的 DC2 又來?

需要捕捉的 DC2 需要一個 server side E2. 這會在 R1 回來前的什麼場景出現?

```
      <- E1
DC1 -> 
      <- E2
R1  ->
```

或者先假設沒有. 但是有警告機制.  
也就是我們只放一組等待, 如果前一組還沒解決, 又有人要放新的一組的話就跳 error.  
反正編輯器場景還可以忍受.  
這樣設計可以比較簡單. 不做一個 queue of 等待.

那等待的東西裡面要不要放 DC1 後的內容呢?
```
       <- E1
DC1 ->
DC2 ->
R1  ->
          triggered
```
還是放好了.
但是這樣我對著 DC1 後的樣子做, 時間上比 DC2 晚, 會不會對 DC2 不好?


---
或者我直接對著 DC1 比較是不是 E1 造成的? 完全忽視 R1 ?

```
❯ 和我討論作法
  我要從 language server side 發送指定版本號的 workspace/applyEdit request 給 client
  會有 client 回來的 edit response 和 onDidChange notification
  但是這兩個 message 的順序不能保證

  我知道如果 edit 成功, 則我發完 request 後的下一個 onDidChange 一定是我的 edit 造成的.
  但是如果失敗則不是.

  我打算忽視告訴我 edit 成功失敗的 reponse,
  取而代之的作法是: 紀錄 edit request, 和接下來的 onDidChange 比對.
  如果比對成功就當作 edit 成功.

  你覺得這個作法可行嗎?
```







