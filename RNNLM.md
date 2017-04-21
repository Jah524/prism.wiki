Prism provides Reccurent Neural Netowork Language Model(RNNLM) which predicts next word with given context.

```clojure
(use 'prism.nlp.rnnlm)

(make-rnnlm your-training-path model-save-path 100 {:workers 4}
;; see Word2Vec section (above) to get to know about these arguments and parameters
;; RNNLM model has .rnnlm extenstion

(use 'prism.util)
(def rnnlm (load-model your-save-path.rnnlm))

;; you can take distributed representation of text or phrase
(text-vector rnnlm ["word1" "word2" "word3"])

;; and resume train, model-path represents your-save-path.rnnlm
(resume-train your-training-path model-path 100 {:workers 4})
```
