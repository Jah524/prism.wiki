Prism provides Reccurent Neural Netowork Language Model(RNNLM) which predicts next word with given context.


```clojure
(require '[prism.nlp.rnnlm :as rnnlm])

(def rnnlm (rnnlm/make-rnnlm "your-training-path" "model-save-path" 100 {:workers 4 :negative 10}))
;; see above section to get to know about these arguments and parameters
;; RNNLM model has .rnnlm extenstion

(require '[prism.nlp.rnnlm :as rnnlm])
(def rnnlm (rnnlm/load-model "your-save-path.rnnlm" nil))

;; you can take distributed representation of text or phrase
(text-vector rnnlm ["word1" "word2" "word3"])

;; and resume train, model-path represents your-save-path.rnnlm
(resume-train "your-training-path" "model-path" {:workers 4})
```

## Using native array for matrix computation

- learning phase

```
(require '[matrix.native :as n])
(require :reload '[prism.nlp.rnnlm :as rnnlm])

(def rnnlm (rnnlm/make-rnnlm "your-training-path" "model-save-path" 100 {:workers 4 :negative 10 :matrix-kit n/native-matrix-kit}))
(def rnnlm (resume-train "your-training-path" "model-path" {:workers 4 :matrix-kit n/native-matrix-kit}))

```

- loading model with native-arrays

```
(require '[prism.nlp.rnnlm :as rnnlm])
(def rnnlm (rnnlm/load-model "your-save-path.rnnlm" n/native-matrix-kit))
```

See [[Using-Native-Arrays]] for more detail.

## Optional parameters

- used by RNNLM
  + `negative`: number of items from negative-sampling (`5`)
  + `initial-learning-rate`: initial learning rate (`0.015`)
  + `min-learning-rate`: minimum learning-rate (`0.0001`)
  + `workers`: number of threads (`4`)
  + `interval-ms`: progression is showed continuously with its given value(`60000` = 1 minute)
  + `skip-lines`: skip lines on given training-file (`0`)
  + `snapshot`: when take snapshot,(`60` = 1 hour when interval-ms is set 60000)
  + `snapshot-path`: where to snapshot saved (no default, snapshot doesn't created unless you give this parameter)

- and these parameters will pass to word-count function comes from [[Word-Counting]]
  + `min-count`: remove low frequency words (`5`)
  + `wc`: initial word count maps (`{}`)
  + `workers`: same as previous one
  + `interval-ms`: same as previous one

