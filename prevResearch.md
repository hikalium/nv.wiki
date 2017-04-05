# 先行・類似研究のまとめ

## グラフ書き換え系
### DACTL
- 公式Web?: https://people.eecs.ku.edu/~kinners/languages/DACTL.htm
- 論文
  - [Dactl: An Experimental Graph Rewriting Language](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.49.4244&rep=rep1&type=pdf)

  - [Dactl: A computational model and compiler target language based on graph reduction](https://www.fujitsu.com/uk/Images/ICL-Technical-Journal-v05i03.pdf#page=153)

### LMNtal
- 早稲田大学上田研究室の成果
- GitHub: https://github.com/lmntal
  - Java
- 階層的グラフ書き換えによるモデル検査言語。
  - グラフ「書き換え」というあたりが非常にProlog的。実際そういう感じの言語のようだ。
- グラフ構造に加え、「膜」(membrane)というものを導入している。これにより、書き換えルールなどのグループ化・階層化を行っている

- [階層グラフ書換え言語LMNtal処理系における非同期実行の実現](http://www.nue.riec.tohoku.ac.jp/jssst2005/papers/05098.pdf)
  - 05098.pdf

- [階層グラフ書き換え言語LMNtalの処理系](https://www.jstage.jst.go.jp/article/jssst/25/2/25_2_2_47/_pdf)
  - 25_2_47.pdf

- [LMNtal並列モデル検査における状態生成数削減および高速化](https://www.jstage.jst.go.jp/article/tjsai/29/1/29_B-TS13_7/_pdf)

### REGREL
- 東達軌, 武田正之 （東京理科大学）
- ソースコード: https://bitbucket.org/htk16/regrel/src
  - Python

- [動的な階層構造に基づくグラフ書き換え言語REGREL+](http://id.nii.ac.jp/1001/00150534/)
  - KJ00008742974.pdf

- [グラフ書換え言語REGRELにおける並行グラフ操作クエリの表現](http://id.nii.ac.jp/1001/00149818/)
  - KJ00006916924.pdf

## 並行（並列）計算関連
- [Models and Languages for Parallel Computation](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.28.1801&rep=rep1&type=pdf)
