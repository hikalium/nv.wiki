## プールシステム
- 変数プールとしてEListを用いる。
- NV_Element構造体に、poolを保持する変数を用意する。
- NV_Elementに対し、poolをセットする関数を用意する。
 - NV_Element_setPool(NV_Pointer e, NV_Pointer pool)
 - この関数は、removeData(e.pool, e), e.pool=pool, pool.pushData(e)を実行する
- EListをfreeする際には、pool==そのリスト、もしくはpool==NULLである子をfreeしてゆく。freeは再帰的に実行される。
 - 削除条件が満たされない要素に関しては、その要素の子については探索しない。
- プール設定は、明示的に指定しない限り自動的に上書きされない。つまり、リストに要素を追加しても、その要素の所属プールは追加先のリストとはならない。
 - ただし、どこにも所属しない要素(e.pool == NULL)ならば、親リストが解放された時に解放されるので、実質的に親リストをプールとしているかのようにあつかわれる。
 