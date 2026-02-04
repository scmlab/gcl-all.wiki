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
所以這邊推導出一個 statement:  
如果 edit request 指定版本, 且 edit 成功, 則下一個處理到的 didChange 就必定是屬於這個 edit 的.



