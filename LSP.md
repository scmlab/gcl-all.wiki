LSP protocol 在 client server 端各有 framework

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
