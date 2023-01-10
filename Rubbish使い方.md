2023/01/10

### semanticsない場合
    (require :gtrail)
    (in-package :rubbish)
    (readkqc "kqc/path/coregraph.kqc")
    (defparameter *enable-semantics* nil)
    (prover-gtrail '(c1))

### semanticsある場合
    (require :gtrail)
    (in-package :rubbish)
    (readkqc "kqc/ml002.kqc")
    (prover-gtrail '(c1))
