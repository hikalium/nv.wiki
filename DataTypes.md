## RealTypeとActType
- RealType
 - その項自体の型。VariableはVariable.
- ActType
 - その項が振舞う型。これは、操作によって異なる。
 - たとえば、Variable型は
  - 読み取り時は格納されている値の型として振舞う
  - 書き込み時はVariable型として振舞う

## NV処理系でサポートされるデータ型
### 変数型
#### エイリアス VAlias
変数に対して別名をつける
#### 整数 VInteger
整数
#### 文字列 VString
文字列
#### 構造体 VStructure
Term列を保持する
#### 構造体要素 VStructureItem

## 評価値について

- 評価値は以下のいずれかになる（Primitive型）
 - (NULL)
 - Operator
 - Imm32s
 - String

- Composite型の評価値は、内部に含まれている最後のPrimitive型の評価値となる

評価値は項の値とは切り離されている（新しく確保してコピーしたNV_Term）なので、安心して使える

- NV_Term

| 元のTermType | 評価値のTermType |
| --- | --- |
| Root | NULL |
| Unknown | NULL |
| Sentence | Sentence内の最後の項の評価値 |
| Variable | 格納されている値の評価値（下記参照） |
| Operator | Operator |
| Imm32s | Imm32s |
| String | String |


- NV_Variable

| VarType | 評価値のTermType |
| --- | --- |
| VNone | NULL |
| VAlias | 参照先のVariableが保持する値の評価値 |
| VInteger | Imm32s（将来的にはInteger） |
| VString | String |
| VStructure | 最後の項の評価値（実質Sentenceだから） |
| VStructureItem | 構造体内の指定Index / Key の評価値 |
