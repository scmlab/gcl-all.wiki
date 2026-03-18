因為 LSP spec 太大, Haskell 的 LSP library 有一部分是從 LSP spec 自動產生的.

某個 "method" (如 "textDocument/didChange") 是 request 還是 notification? 是 client 還是 server 發的? params / result 的格式? 這些都可以由 method 決定.

Haskell LSP 這邊使用了 type family, 讓 Handler 的 type 由 method 來決定. (indexed by method / function of method)


lsp-2.7.0.1/src/Language/LSP/Server/Core.hs
```Haskell
{- | The type of a handler that handles requests and notifications coming in
 from the server or client
-}
type family Handler (f :: Type -> Type) (m :: Method from t) = (result :: Type) | result -> f t m where
  Handler f (m :: Method _from Request) = TRequestMessage m -> (Either (TResponseError m) (MessageResult m) -> f ()) -> f ()
  Handler f (m :: Method _from Notification) = TNotificationMessage m -> f ()
```

這邊類似用 value level 的 case 來決定 Handler 的形狀, 不過是在 type level 做.  
如果是 Request, 則會有個 `(Either (TResponseError m) (MessageResult m)` 的 "responder" (callback / CPS). 是 Notification 則沒有.

每個 Method 是 from client 還是 from server, 是 Request 還是 Notification:  
lsp-types-2.3.0.1/generated/Language/LSP/Protocol/Internal/Method.hs
```Haskell
-- | A type representing a LSP method (or class of methods), intended to be used mostly at the type level.
type Method :: MM.MessageDirection -> MM.MessageKind -> Kind.Type
data Method f t where
  Method_TextDocumentImplementation :: Method MM.ClientToServer MM.Request
  Method_TextDocumentTypeDefinition :: Method MM.ClientToServer MM.Request
  Method_WorkspaceWorkspaceFolders :: Method MM.ServerToClient MM.Request
  ...
  Method_CustomMethod :: GHC.TypeLits.Symbol -> Method f t
```

而 MessageResult 也是 type family, 用 method 決定 result type.  
lsp-types-2.3.0.1/generated/Language/LSP/Protocol/Internal/Method.hs
```Haskell
-- | Maps a LSP method to its result type.
type MessageResult :: forall f t . Method f t -> Kind.Type
type family MessageResult (m ::  Method f t) where
  MessageResult Method_TextDocumentImplementation = (Language.LSP.Protocol.Internal.Types.Definition.Definition Language.LSP.Protocol.Types.Common.|? ([Language.LSP.Protocol.Internal.Types.DefinitionLink.DefinitionLink] Language.LSP.Protocol.Types.Common.|? Language.LSP.Protocol.Types.Common.Null))
  MessageResult Method_TextDocumentTypeDefinition = (Language.LSP.Protocol.Internal.Types.Definition.Definition Language.LSP.Protocol.Types.Common.|? ([Language.LSP.Protocol.Internal.Types.DefinitionLink.DefinitionLink] Language.LSP.Protocol.Types.Common.|? Language.LSP.Protocol.Types.Common.Null))
  MessageResult Method_WorkspaceWorkspaceFolders = ([Language.LSP.Protocol.Internal.Types.WorkspaceFolder.WorkspaceFolder] Language.LSP.Protocol.Types.Common.|? Language.LSP.Protocol.Types.Common.Null)
  MessageResult Method_WorkspaceConfiguration = [Data.Aeson.Value]
  MessageResult Method_TextDocumentDocumentColor = [Language.LSP.Protocol.Internal.Types.ColorInformation.ColorInformation]
  ...
  MessageResult (Method_CustomMethod s) = Aeson.Value
```

---

lsp-types-2.3.0.1/src/Language/LSP/Protocol/Message/Types.hs
```Haskell
-- | Typed request message, containing the correct parameter payload.
data TRequestMessage (m :: Method f Request) = TRequestMessage
  { _jsonrpc :: Text
  , _id :: LspId m
  , _method :: SMethod m
  , _params :: MessageParams m
  }
  deriving stock (Generic)

data TResponseError (m :: Method f Request) = TResponseError
  { _code :: LSPErrorCodes |? ErrorCodes
  , _message :: Text
  , _xdata :: Maybe (ErrorData m)
  }
  deriving stock (Generic)
```

lsp-types-2.3.0.1/generated/Language/LSP/Protocol/Internal/Method.hs
```Haskell
-- | A singleton type for 'Method'.
type SMethod :: forall f t . Method f t -> Kind.Type
data SMethod m where
  SMethod_TextDocumentImplementation :: SMethod Method_TextDocumentImplementation
  SMethod_TextDocumentTypeDefinition :: SMethod Method_TextDocumentTypeDefinition
  ...
  SMethod_CustomMethod :: forall s . GHC.TypeLits.KnownSymbol s => Data.Proxy.Proxy s -> SMethod (Method_CustomMethod s)

-- | Maps a LSP method to its parameter type.
type MessageParams :: forall f t . Method f t -> Kind.Type
type family MessageParams (m ::  Method f t) where
  MessageParams Method_TextDocumentImplementation = Language.LSP.Protocol.Internal.Types.ImplementationParams.ImplementationParams
  MessageParams Method_TextDocumentTypeDefinition = Language.LSP.Protocol.Internal.Types.TypeDefinitionParams.TypeDefinitionParams
  MessageParams Method_WorkspaceWorkspaceFolders = Maybe Data.Void.Void
  ...
  MessageParams (Method_CustomMethod s) = Aeson.Value
```