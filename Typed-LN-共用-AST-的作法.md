# Typed LN：AbstractLN 與 Typed 共用 AST 的作法

2026-12-18 整理。程式碼以 main 91700acd 為準，其 `gcl/` 與 `locally_nameless` 915c615b 相同。本文只整理選項，實際採用哪一種由 SCM 決定。

## 1. 現況

- LN 目前只做到 abstract 這一層，也就是 `Syntax.AbstractLN`（SCM 寫的，經 #266 進入 main）。用到它的只有 `ToAbstractLN`、`Render.Syntax.AbstractLN`、`Pretty.AbstractLN` 和 `Test.ToAbstractLN`，server 還沒接上。
- Typed 這一層沒有 LN 的 AST，upstream 也沒有相關的 branch。
- LCamel/gcl-all fork 上的 `reduce5` branch（fcf85252，尚未進 main）裡的 `Syntax.Typed.LocallyNameless`，是包在 named `Typed.Expr` 外面的一層 LN view（`Bound Int Expr | Node Expr [Term]`），並不是新的 AST。

### AbstractLN 與 Typed 的差異

`Typed` 基本上就是 named `Abstract` 再加上 type。`AbstractLN` 則是另外設計、較精簡的一套 core。

| | `AbstractLN` | `Typed`（main） |
|---|---|---|
| 變數 | `Var (FName Text \| BName Int)`，不區分 var 和 con | `Var Name Type` / `Const Name Type`。不過 `infer` 會把 `A.Const` 也轉成 `T.Var`，所以沒有任何地方會產生 `T.Const` |
| 運算子、陣列、tuple | 一律寫成 `App (Lit (Op o)) …`，`ArrIdx`、`ArrUpd`、`Pr` 也一樣；用的是新的 `BuiltInOp.Op` | 各有自己的 constructor：`Op`、`ArrIdx`、`ArrUpd`、`Tuple`、`OutT`；用的是舊的 `Common.Types.Op` |
| Binder | `Lam Text`、`Quant [Text]`，名字只是 hint | `Lam Name Type`、`Quant [(Name, Type)]` |
| Type | 自成一套：`TLit`、`TVar Var`、`TApp`、`TForall`。user-defined type 也用 `TVar (FName …)` 表示；沒有 array interval | 沿用 named `Abstract.Type`（`TArray Interval`、`TData`、`TMetaVar`…），interval 裡放的是 named `Abstract.Expr` |
| Pattern / Lit | `PattConstructor (Either Lit Text)`；`Lit` 裡包含 `Op` | 沿用 named `Abstract.Pattern` / `Lit` |
| Program | 扁平的 record；con/var 是整個 program 的 binder | `[Definition] [Declaration] …`，global 用 `Name` 表示 |
| 只有 Typed 有 | — | `Subst Expr [(Name, Expr)]`（由 WP 產生）、帶 `Type` 和 `Env` 的 Hole、帶 `Env` 的 `Spec`、`Block`（`ToAbstractLN` 遇到 `Block` 時是 `undefined`） |

兩邊的 binding structure 一樣：`Lam` 綁一個 binder；`Quant` 的 binder 涵蓋 range 和 body，不涵蓋 op；case clause 綁的是 pattern 裡的 binder。

不過有兩個 convention 和 reduce5 的 LN 不同，已用 probe 確認（見附錄 A）：

- **Case binder 的順序**：AbstractLN 把 pattern 的第一個 binder 編為 `BName 0`；而 `Quant`、`Lam`、`TForall` 和 program 都是把最後一個 binder 編為 0。reduce5 的 `fromExpr` 則一律把最後一個編為 0。
- **Global**：在 raw AbstractLN 裡，con/var 是 bound 的，要經過 `openProgram` 才會變成 `FName`。Typed 和 reduce5 則從一開始就把 global 當成 free name，也就是 `Subst` 的 key。

### 目前重複的處理邏輯

1. **Front-end**：`ToAbstract`（377 行）只做語法轉換，scope 錯誤要等到 Type2 查 `Env` 時才會報出。`ToAbstractLN`（775 行）則自己做 scope resolution，自己檢查名稱重複、arity 和 con assignment，definition 的分組與 desugar 也自己處理。
2. **每種 AST 各寫一份的 instance**：`Free`、`MaybeRanged`、`Operator`、`Render`、`Pretty`。三種 AST 加起來約 2150 行，還不包括 named 版的 `Free`（它放在 `GCL.Common`）。
3. **「哪個 child 位於哪些 binder 底下」**：這件事被寫了很多次。
   - AbstractLN：`Scope.hs` 的 `open` 和 `close` 各自逐個 constructor 手寫。
   - Typed：`Structure.childBinders`、`Instances.Free`、`Instances.Substitution`、`Subst2`、`Subst3.scopeGroups`、`Definition.children` 和 `Reduce4` 各有一份。
   - 唯一 generic 的是 reduce5 的 LN，它只依賴 `Structure` 的 `pathChildren`、`childBinders`、`withPathChildren` 三個 function。
4. **Fresh name**：有三套。`Scope.fresh` 產生 `x0`、`x1`；Typed 用 `Fresh` monad；reduce5 的 `availableName` 產生 `?x_k`。
5. **Pattern binder 工具**：`extractBinders` 有三份（concrete、named、LN），rename 有兩份（`Scope.renameBinders`、`Structure.renamePatternBinders`）。

另有兩處，要等 AbstractLN 上開始做 transformation 才會碰到：

- **顯示時替 binder 選名字**：`Render/Syntax/AbstractLN.hs` 裡的 `Lam` 會避開 free variables，但 `Quant` 和 `Case` 呼叫的是 `openQuant []` 和 `openCaseBranch []`，完全不做迴避。目前的 term 都直接來自原始碼，有 shadowing 保護，所以不會出錯；一旦在 AbstractLN 上做 substitution 或 β，就會發生 capture。reduce5 的 `toExpr` 解決的正是這個問題。
- **核心演算法**：type inference、WP、SMT、Reduce4 都只接受 named `Typed`。AbstractLN 要接進 server，只有兩條路：
  - (a) 寫一個新的 type checker 產生 typed LN，下游全部改寫。
  - (b) 先 `openProgram`、把所有 binder 都 open 開，再 elaborate 回現在的 named `Typed`。這樣下游不用動，LN 只負責 scope。

## 2. 共用 AST 的五種作法

以下依共用程度由少到多排列。

### 作法 1：兩個 AST，只共用 binder 介面

```haskell
class Binding e where
  children     :: e -> [e]
  childScopes  :: e -> [Int]       -- 每個 child 外面多了幾個 binder
  withChildren :: e -> [e] -> e
  varOf        :: e -> Maybe Var
  setVar       :: Var -> e -> e    -- 保留原節點的 type 和 range

close :: Binding e => [(Text, Int)] -> e -> e   -- open、shift、freeVars 也一樣只寫一次
```

- **共用**：open/close/shift/freeVars/substitution 這類與 binder 相關的演算法。
- **不共用**：data type、Located、Render、Pretty、Operator 仍然各兩份。
- **風險**：`children` 與 `withChildren` 的順序必須一致。reduce5 用長度檢查加上 `error` 來把關。
- reduce5 對 named `Typed.Expr` 就是採用這個作法（`Structure.pathChildren` / `childBinders` / `withPathChildren`），所以現有的 `Typed` 可以直接套用。

### 作法 2：一個 AST，加上 annotation 參數

```haskell
data Expr a
  = Lit a Lit (Maybe Range)
  | Var a Var (Maybe Range)
  | App (Expr a) (Expr a) (Maybe Range)
  | Lam Text a (Expr a) (Maybe Range)
  | Quant (Expr a) [(Text, a)] (Expr a) (Expr a) (Maybe Range)
  | Case (Expr a) [(Pattern a, Expr a)] (Maybe Range)
  | Subst (Expr a) [(Var, Expr a)]
  | ...
  deriving (Eq, Show, Functor, Foldable, Traversable)

type UExpr = Expr ()     -- ToAbstractLN 的輸出
type TExpr = Expr Type   -- type checker 的輸出
```

- **共用**：data type 本身，以及 open/close、Free、Located、Render、Pretty。這些 function 對 `a` 是多型的，只需寫一次。SCM 現有的 `Scope.hs` 大致上只是 pattern 裡多一個欄位。
- **`deriving Traversable` 順帶得到的好處**：
  - inference 結束後套用 type substitution，只要寫 `fmap (applySubst s)`，不必再手寫 `GCL.Type2.Subst.applySubstExpr`。
  - inference 開始時，可以用 `traverse (const freshTVar)` 在每個 annotation 位置填入 fresh type variable。
  - 手寫 traversal 容易漏掉欄位，main 的 `applySubstExpr` 就漏了 `Quant` 的 binder type（見第 5 節）。
- **代價**：
  - 只有 typed 才有的節點（如 `Subst`）也得放進共同型別。untyped 階段雖然不會出現這種節點，但因為開了 `-Werror=incomplete-patterns`，只給 untyped 用的 function 也必須處理它。現在的 `Typed` 也是如此：WP 的輸入和輸出是同一個型別。
  - 只能有一個 annotation 型別。hole 需要的 `Env` 不是 `Type`，得另外設計（見第 3 節）。
  - 下游（WP、SMT、Render）目前比對的 `ArrIdx`、`ArrUpd`、`Tuple`、`Op`，在 AbstractLN 裡都是 `App (Lit (Op …))` spine，需要改寫，或用 pattern synonym 補上。作法 3、4 也有同樣的問題。
- **更省事的變形**：不加參數，直接放 `Maybe Type`。但這樣型別系統分不出 typecheck 前後的差別，下游到處都得寫 `fromMaybe (error …)`。

### 作法 3：Trees That Grow（GHC 本身的作法）

```haskell
data Untyped; data Typed
type family XVar p;  type instance XVar Untyped = ();    type instance XVar Typed = Type
type family XExpr p; type instance XExpr Untyped = NoCon; type instance XExpr Typed = PendingSubst

data Expr p = Var (XVar p) Var (Maybe Range) | App (Expr p) (Expr p) (Maybe Range) | ... | XExpr !(XExpr p)
data NoCon   -- 沒有 constructor
```

- 每個 constructor 在不同 phase 可以有不同的欄位，例如 hole 可以定義成 `XHole Typed = (Type, Env)`。
- 只有 typed 才有的節點放在 extension constructor：
  - `XExpr Untyped` 是空型別，而且欄位是 strict，所以只處理 `Expr Untyped` 的 function 可以完全不寫 `XExpr` 這個 case。這等於在型別上保證 untyped 階段不會出現 `Subst`。
  - 已在 GHC 9.8.4 加上 `-Wall -Werror=incomplete-patterns` 試過：strict 欄位可以編譯通過；改成 lazy 欄位則會報 `not matched: XExpr _`（見附錄 C）。
- **代價**：
  - 樣板很多：每個 X-field 都要一個 type family；`Show`、`Eq` 要寫 standalone deriving，並附上一長串 constraint。
  - 跨 phase 共用的 function（open/close）碰到 `XExpr` 時，需要 phase-generic 的處理，通常得再多一個 class。
  - 不能 `deriving Functor`，作法 2 免費得到的 traversal 都得自己寫。
  - type error 較難讀，對學生來說門檻較高。
- 只有 Untyped、Typed 兩個 phase 時，大部分彈性都用不上。

### 作法 4：Base functor（recursion schemes）

```haskell
data ExprF r
  = VarF Var (Maybe Range) | AppF r r (Maybe Range) | LamF Text r (Maybe Range)
  | QuantF r [Text] r r (Maybe Range) | CaseF r [(Pattern, r)] (Maybe Range) | ...
  deriving (Functor, Foldable, Traversable)

type UExpr = Fix ExprF           -- data-fix
type TExpr = Cofree ExprF Type   -- free：每個節點都帶 type
```

- binder 資訊集中寫成一個 function，例如 `scoped :: ExprF r -> ExprF (Int, r)`，標出每個 child 外面多了幾個 binder。open/close/shift/freeVars 都寫成 generic fold，由 `Fix` 和 `Cofree` 共用。
- `Cofree` 讓每個節點都帶有 type，`typeOf` 直接讀出即可。
- **代價**：
  - 每次 pattern match 都得穿過 `Fix` 或 `:<`（可以用 pattern synonym 彌補），和現有 codebase 的寫法差異最大。
  - WP 和化簡每建立一個新節點，都要先算出它的 type。
- `data-fix` 和 `free` 已經在 dependency closure 裡，加進 `package.yaml` 不需要額外下載。

### 作法 5：使用現成的 binding library

- **`unbound-generics`**：內部本身就是 locally nameless。用 `Bind`、`Name` 標出 binder 後，GHC.Generics 會自動 derive alpha-equivalence、free variables 和 substitution；`unbind` 會給出 fresh 名字。
- **`bound`**：以 nested type 編碼 de Bruijn（`Scope b Expr a`），substitution 就是 `>>=`。
- **代價**：
  - 需要新增 dependency，AST 也得改用 library 的型別重寫，和 SCM 已寫好的 AbstractLN 差異最大。
  - 兩者的 fresh name 都是機器產生的。顯示名稱的處理（像 reduce5 `toExpr` 那樣保留原名、必要時才改）仍要自己寫。
  - `bound` 要求 AST 在變數參數上是 Monad，和 type annotation 搭配起來不太自然。

## 3. 不論選哪種作法，都要先決定的事

1. **Annotation 放在哪裡**：
   - 像現在的 `Typed` 一樣，只放在 leaf（`Lit`、`Var`、chain op、hole）和 binder，其他節點用 `typeOf` 算。WP 和化簡新建 `App` 時不必給 type。
   - 或者每個節點都放（作法 4 的 `Cofree`）。這樣 `typeOf` 不必計算，但每個新節點都要先算出 type。
2. **`Subst` 的 key 用 `Var`**：AbstractLN 會在 program 層把 con/var close 成 `BName`，key 也必須跟著一起 open/close。
3. **Hole**：在 LN 裡，hole 的 local scope 由它所在的位置決定。一個選項是讓 hole 帶著自己的 local context，例如 `EHole h [Expr a]`，初始值為 identity；open/close/β 都把這個 list 當成一般 children 處理。這樣 `Env` 只需記錄 globals。Reduce4 在 hole 上保留 pending `Subst`（7b2b0ea5），處理的也是這一類問題。
4. **Annotation 裡的 type variable 由誰 bind**：以 `len : L a -> Int` 的 body 為例，annotation 裡會出現 `a`。但 AbstractLN 的 val 存成 `(Name, Maybe Type, Maybe Expr)`，body 並不在 signature 的 `TForall` 底下。可以在 open signature 時一併 open body 的 annotation（作法 2、4 用 `fmap` 即可做到），或為 body 改用 fresh 的 `FName`。
5. **Case binder 的 index 順序**：要先統一（見第 1 節）。否則把 reduce5 的演算法搬過去時，每個 case 都得特別處理。

## 4. 建議

- **首選作法 2（`Expr a`）**：
  - 改動集中在 AbstractLN 的 data type。SCM 寫好的 `Scope`、`ToAbstractLN`、Render，大多只是 pattern 裡多一個欄位。
  - 不需要新的 dependency。
  - derived traversal 能避免 `applySubstExpr` 那種漏掉欄位的 bug。
  - `Subst` 直接放進共同型別。
- **phase 變多時再考慮 TTG**：例如又多出 renamed、desugared 等 phase，或者確實需要「WP 之前不會有 `Subst`」這種型別上的保證。
- **typed 暫時不改成 LN 時用作法 1**：如果只想先重用 reduce5 的演算法，作法 1 最便宜，reduce5 本來就是這樣寫的。

## 5. 附帶發現：`Quant` 的 binder type 沒有套用最後的 substitution

`GCL.Type2.Subst.applySubstExpr` 原封不動地複製 `T.Quant` 的 binder list。`inferQuant` 只對 binder type 套用自己的 local substitution，所以如果 binder 的 type 要靠後面的 constraint 才能確定，它就會一直停留在 type variable：

- `{: f x = <| && i : i = x : True |> && x > 0 :}`：binder `i` 的 type 是 `TVar t1`，body 裡的 `i` 卻是 `Int`。
- 對照組 `g x = x > 0 && <| && i : i = x : True |>`：binder `i` 是 `Int`。

尚未實際跑到 SMT 驗證。SMT 的 `genVariable` 遇到既不是 `TBase` 也不是 arrow 的 type 時，會丟出 "Unsupported type lookup"，所以展開到這種 quantifier 的 PO 可能會失敗。要確認影響，需要讓一個 PO 展開 `f` 之後送進 SMT。

## 附錄 A：binder index 的 probe

Probe 用 `Syntax.Parser.scanAndParse` 搭配 `ToAbstractLN.toAbstract`，在 `gcl/` 下以 `stack exec -- ghc -package gcl` 編譯。

輸入一：

```
{:
  data P a b = C a b
  fstP : P a b -> a
  fstP (C h t) = h
:}
```

`fstP` 的 body（去掉 range）：

```
Lam "_" (Case (Var (BName 0)) [(PattConstructor (Right "C") [PattBinder "h", PattBinder "t"], Var (BName 0))])
```

clause body 裡的 `h` 是 `BName 0`，也就是 pattern 的第一個 binder。

輸入二：

```
con N : Int
{ <| + i j : 0 <= i < N && 0 <= j < N : i |> = 0 }
```

在 quantifier 裡，`i` 是 `BName 1`，`j` 是 `BName 0`，`N` 是 `BName 2`。換句話說，最後一個 binder 是 0，而 con 在 raw 形式裡是 bound 的。

## 附錄 B：`Quant` binder type 的 probe

Probe 依序走 `runAbstractTransform` → `evalDependencyResolution` → `runToTyped`，然後收集 typed definition 裡每個 `T.Quant` 的 binder type，以及每個 `T.Var` 的 type。

```
f : Int -> Bool
  quant binders: [("i", TVar t1)]
  var uses:      [("i", Int), ("x", Int), ("x", Int)]
g : Int -> Bool
  quant binders: [("i", Int)]
  var uses:      [("x", Int), ("i", Int), ("x", Int)]
```

## 附錄 C：編譯檢查用的草稿

以下兩個檔案都在 `gcl/` 下，用 `stack exec -- ghc -fforce-recomp -Wall -Werror=incomplete-patterns -c <file>`（GHC 9.8.4）編譯通過。把 `TTG.hs` 的 `XExpr !(XExpr p)` 改成 lazy 的 `XExpr (XExpr p)` 之後，會得到：

```
error: [GHC-62161] [-Wincomplete-patterns, Werror=incomplete-patterns]
    Patterns of type ‘Expr Untyped’ not matched: XExpr _
```

`Ann.hs`（作法 2）：

```haskell
{-# LANGUAGE DeriveTraversable #-}
-- Approach 2: one AST with an annotation parameter
module Ann where

data Var = FName String | BName Int deriving (Eq, Show)
data Pattern a = PattBinder String a | PattWildcard | PattConstructor String [Pattern a]
  deriving (Eq, Show, Functor, Foldable, Traversable)
data Expr a
  = Lit a Int
  | Var a Var
  | App (Expr a) (Expr a)
  | Lam String a (Expr a)
  | Quant (Expr a) [(String, a)] (Expr a) (Expr a)
  | Case (Expr a) [(Pattern a, Expr a)]
  | Subst (Expr a) [(Var, Expr a)]   -- typed-only in practice
  deriving (Eq, Show, Functor, Foldable, Traversable)

-- written once, used at Expr () and Expr Type
close :: [(String, Int)] -> Expr a -> Expr a
close xis e = case e of
  Lit {} -> e
  Var t (FName x) -> maybe e (Var t . BName) (lookup x xis)
  Var {} -> e
  App f x -> App (close xis f) (close xis x)
  Lam x t b -> Lam x t (close (shift 1) b)
  Quant op xs r b -> Quant (close xis op) xs (close (shift (length xs)) r) (close (shift (length xs)) b)
  Case m cls -> Case (close xis m) [(p, close (shift (binders p)) b) | (p, b) <- cls]
  Subst s tbl -> Subst (close xis s) [(closeV k, close xis v) | (k, v) <- tbl]
  where
    shift n = [(x, i + n) | (x, i) <- xis]
    closeV (FName x) = maybe (FName x) BName (lookup x xis)
    closeV v = v
    binders (PattBinder _ _) = 1
    binders PattWildcard = 0
    binders (PattConstructor _ ps) = sum (map binders ps)

data Type = TInt | TBool | TMeta Int deriving (Eq, Show)

-- type substitution after inference: no hand-written traversal, cannot forget a field
applySubst :: [(Int, Type)] -> Expr Type -> Expr Type
applySubst s = fmap go where
  go (TMeta i) = maybe (TMeta i) id (lookup i s)
  go t = t
```

`TTG.hs`（作法 3）：

```haskell
{-# LANGUAGE TypeFamilies, EmptyDataDecls, EmptyCase, StandaloneDeriving, FlexibleContexts, UndecidableInstances #-}
-- Approach 3: Trees That Grow, typed-only node as an extension constructor
module TTG where

data Untyped
data Typed
data NoCon                                -- no constructors: "cannot happen"
data Type = TInt | TBool deriving (Eq, Show)

type family XVar p
type instance XVar Untyped = ()
type instance XVar Typed = Type
type family XExpr p
type instance XExpr Untyped = NoCon
type instance XExpr Typed = PendingSubst

data Expr p
  = Var (XVar p) String
  | App (Expr p) (Expr p)
  | XExpr !(XExpr p)                      -- strict: lets the coverage checker see NoCon is empty
data PendingSubst = PendingSubst (Expr Typed) [(String, Expr Typed)]

deriving instance (Show (XVar p), Show (XExpr p)) => Show (Expr p)
deriving instance Show PendingSubst
instance Show NoCon where show x = case x of {}

-- untyped-only function: no XExpr equation, must compile under -Werror=incomplete-patterns
size :: Expr Untyped -> Int
size (Var _ _) = 1
size (App f x) = size f + size x
```
