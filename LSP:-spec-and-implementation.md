## 現實

我們並不是活在真空中  
LSP protocol 在 client server 端各有 framework
我們先接受 LSP 規範的限制  
也要接受 VS Code core API / vscode-languageclient / Haskell LSP server 實作的限制

我們 client 端用的是 TypeScript 的 vscode-languageclient 9.0.1  
Server 端用的是 Haskell 的 lsp-2.7.0.1

## 內容狀態的維護

Server 端會維護一個在 memory 中的 VFS  
使用者即便在 editor 中還沒有 save to disk  
VFS 中也會有 editor 中的資料  
這是怎麼做到的呢?

Client 會先發送 didOpen notification 並包含著檔案的完整內容
此時宣告 client 控制著這個檔案  
server 不該從 disk 讀取

再來由 client 發送 `textDocument/didChange` 給 server  
Server framework 用此來更新 VFS 的內容  
我們這邊選用的是 incremental update

LSP 保障 didChange 的版本號必定增加, 但不保證一次只會加一:
```
interface VersionedTextDocumentIdentifier extends TextDocumentIdentifier {
	/**
	 * The version number of this document.
	 *
	 * The version number of a document will increase after each change,
	 * including undo/redo. The number doesn't need to be consecutive.
	 */
	version: integer;
}
```

## Thread

如果 server 端我們沒有另外建立 thread  
則 lsp-2.7.0.1 只會有一個 thread  
所有 client 來的 message 將會循序執行  
也因此不用考慮 server 本身的 concurrent issues

如果任何 handler 正在執行的時候 didChange 來了  
則在 thread 離開 handler 前, VFS 的內容是不會被更新的  
因為 didChange 會 queue 住等待 thread 來處理

## 順序

LSP spec 沒有完全保證 request / response / notification 之間的順序  
實作也沒有  
(我們還沒有探索如何在 client middleware 製造 message order 的作法)

從 spec 可得出, client 會送出版本一直增加的 didChange notification  
我們可以以此為主軸 如同 clock 一般的存在  
其餘的相對順序則需要從因果關係來推導

## Server edit request / edit response / didChange

Server 送出 workspace/applyEdit request
其 response 和 didChange notification 間沒有順序
也就是說 可能是這樣  
```
    <- edit request
-> edit response
-> didChange v10
-> didChange v20
```
也可能是這樣
```
    <- edit request
-> didChange v10
-> edit response
-> didChange v20
```
甚至可能是這樣
```
    <- edit request
-> didChange v10
-> didChange v20
-> edit response
```

如果 edit response 晚發生, 在那個時間點做處理會比較難以想像.

## Server edit 的 property

我們推論系統有以下的 property:

如果 edit request 指定版本, 且 edit 成功, 則下一個處理到的 didChange 就是(*)屬於這個 edit 的.

假設現在 server VFS 的 version 是 v10.

下一個 didChange 的 version 不會小於 10, 因為
1. 要處理完 v10 的 message VFS 才會是 v10
2. didChange 的 version 是嚴格遞增的

下一個 didChange 不會是別的 edit 造成的, 因為
1. client 端版本先改才會送 didChange (從實作看)
2. workspace/applyEdit 指定版號, client 會先檢查版本相等才修改 (從實作看, spec 也是)
3. 如果編輯要能成功, 必須要在版本修改前發生

此處我們假設:
- 假設檢查版本和發出修改之間沒有別人發出修改 (實作限制)
- 發出修改 / 版本號增加 / 發出 didChange 的順序和沒有人插隊 (沒有想更仔細)

藉由這個 property, 我們可以儘早結束一個 editing cycle, 讓後面的 response / didChange 邏輯可以確定地處理.

response 先來: 很快知道成敗(並紀錄)
didChange 先來: 比對改過的 VFS 和我們預先計算的檔案內容來判斷成敗

也就是我們不用擔心 response 很晚來. 我們建立了很快就知道成敗的方法.
