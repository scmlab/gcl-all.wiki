Load 和 Refine 會在 server 端引發 source code 的 editing.

我們採取的策略是: server 計算出想要的 edits (範圍以及新內容), 計算出新的 source, 並根據新 source 算出對應的新 state.

外部機制再和 client 互動, 如果 edit 成功才用新 state 取代舊 state, 否則就忽視新 state.

## 確認 edit 成功的機制

"如何確認 edit 成功" 和 "如何算出新 state" 是分開的. 我們可以更換確認成功的機制.

目前將採用的機制是: 在下一個 onDidChange 進行 source 比對. 比對相同則為成功.
