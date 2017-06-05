Prism provides Reccurent Neural Netowork Language Model(RNNLM) which predicts next word with given context.


```clojure
(require '[prism.nlp.rnnlm :as rnnlm])
(def rnnlm (rnnlm/make-rnnlm "your-training-path" "model-save-path.rnnlm" 100 :gru {:workers 2 :negative 5}))

(require '[prism.util :as util])
(def rnnlm (util/load-model "your-save-path.rnnlm"))

;; you can take distributed representation of text or phrase
(rnnlm/text-vector rnnlm ["word1" "word2" "word3"]) => #vectorz/vector [0.5559875183548029,0.6338452816753448,0.49570920352227194 ...]

;; and resume train, model-path represents your-save-path.rnnlm
(rnnlm/resume-train "your-training-path" "model-path.rnnlm" {:workers 4})
```

## Optional parameters

- used by RNNLM
  + `negative`: number of items from negative-sampling (`5`)
  + `initial-learning-rate`: initial learning rate (`0.015`)
  + `min-learning-rate`: minimum learning-rate (`0.0001`)
  + `workers`: number of threads (`4`)
  + `interval-ms`: progression is showed continuously with its given value(`60000` = 1 minute)
  + `skip-lines`: skip lines on given training-file (`0`)
  + `snapshot`: when model takes snapshot,(`60` = 1 hour when interval-ms is set 60000, if you want to disabled to create snapshot, specify `0`)

- and these parameters will pass to word-count function comes from [[Word-Counting]]
  + `min-count`: remove low frequency words (`5`)
  + `wc`: initial word count maps (`{}`)
  + `workers`: same as previous one
  + `interval-ms`: same as previous one

