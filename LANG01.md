## LANG01
- nv/experimentalのデフォルト言語
- （nv/experimentalでは、構文や演算子を自由に追加する機能は重視されていない（できるけれども））

### 等しいことと等しくないこと
二種類の考え方がある

1. IDが等しい（完全に同一のオブジェクトを指している）
2. そのIDが表現するデータが、値として等しい（IDは等しくなくてもいい）

1が成立するなら2も成立するが、逆は成り立たない。

それぞれ以下の関数で表現される。

1. `int NV_ID_isEqual(const NV_ID *a, const NV_ID *b);`
2. `int NV_ID_isEqualInValue(const NV_ID *a, const NV_ID *b);`