20190317日
昨日、KPを組み込む作業をした。
KPでなくても、助詞の働きを表現できるはずなので、data/jp001.cnfで確認した。
これの表現がシンプルになるだけのはず。

助詞ではなく、単純にkeywordを使う表現で何ができるのか。

SQL文というかDBがFOLにどういう制約をかけているのか。

データはGround Unit Clauseとし、Queryのみに論理式が対応する。

* KP unifyに基づくresolutionを作った。
元のものはload_cheaplogic.jlで読み込まれ、KP版はload_kplogic.jlで読み込む。
おもしろいことにsimpleproverのinterfaceはかわっていない。

