## Node Type
保存データ（つまりグラフ構造）のノードにおけるデータの区別。
以下の4つしか定義しない。
- kNone
- kRelation
- kBLOB
- kString
- kInteger

## TermType
ノードがどんな意味のデータを持っているのかという区別。TermTypeそれ自体が一つのノード。これに対して
```
(何かのノード) -- NODEID_TERM_TYPE --> (TermTypeを説明する文字列が入ったノード)
```
とすれば、（何かのノード）のTermTypeを指定できる。
- Array
- Variable
- Op
- StrLiteral(kStringのうち、文法上文字列として扱うことを強制する)