## 現實

我們並不是活在真空中  
LSP protocol 在 client server 端各有 framework

我們先接受 LSP 的規範  
再來要接受 VS Code core API / vscode-languageclient / Haskell LSP server 實作的限制

我們 client 端用的是 TypeScript 的 vscode-languageclient 9.0.1  
Server 端用的是 Haskell 的 lsp-2.7.0.1

Server 端會維護一個在 memory 中的 VFS  
使用者即便還沒有 save to disk  
VFS 中也會有 editor 中的資料  
這是由 client 發送 `textDocument/didChange` 給 server  
Server framework 用此來更新 VFS 的內容

## Thread

如果 server 端我們沒有另外建立 thread  
則 lsp-2.7.0.1 只會有一個 thread  
如果任何 handler 正在執行的時候 didChange 來了  
則在 thread 離開 handler 前, VFS 的內容是不會被更新的  
因為 didChange 會 queue 住等待 thread 來處理

## 順序

LSP spec 沒有完全保證 request / response / notification 之間的順序  
實作也沒有  
(我們還沒有探索如何在 client middleware 製造 message order 的作法)

LSP 保障版本必定增加, 但不保證一次加一:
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

從 spec 可得出, client 會送出版本一直增加的 didChange notification  
我們可以以此為主軸 如同 clock 一般的存在  
其餘的相對順序則需要從因果關係來推導




