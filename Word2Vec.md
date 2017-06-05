Now prism has word2vec learns by skip-gram with negative-sampling.
Here is a basic usage.

```clojure
(require '[prism.nlp.word2vec :as w2v])

(def model (w2v/make-word2vec "your-training-path.tok" "model-save-path" 100 {:workers 6}))
```

Above exmaple specifies hidden size as 100 and learn `your-training-path.tok` with 6 workers as options, see Parameters section of this page for more details.
`your-training-file.tok` should have tokenized lines, you can find [[Word-Counting]] for more details.
Once learning finished, you can see learned model at model-save-path with .w2v and .w2v.em extensions.
Then embeddings are l2-normalized automatically.

You can use learned word-embedding as following steps.

```clojure
(require '[prism.nlp.word2vec :as w2v])
(def em (w2v/load-embedding "your-save-path.w2v.em" nil))

(word2vec em "word");-> you got something like #object["[F" 0x22f4f82c "[F@22f4f82c"]
(seq (word2vec em "word"))

```

Word embeddings are represented as float-array, so if you want to see their values you can use `seq` or `clojure.pprint/pprint` functions.


## Work on embeddings

- get similarity between words

```clojure
(prism.util/similarity (word2vec em "word1") (word2vec em "word2"))
```

## Using native array for matrix computation

- learning phase

```
(require '[matrix.native :as n])
(require '[prism.nlp.word2vec :as w2v])

(def model (w2v/make-word2vec "your-training-path.tok" "model-save-path" 100 {:workers 6 :matrix-kit n/native-matrix-kit}))
```

- loading model with native-arrays

```
(require '[matrix.native :as n])
(require '[prism.nlp.word2vec :as w2v])
(def model (w2v/load-model "your-save-path.w2v" n/native-matrix-kit))
(def em (w2v/load-embedding "your-save-path.w2v.em" n/native-matrix-kit))
```

See [[Using-Native-Arrays]] for more detail.

## Arguments of `make-word2vec`

- `your-trainig-path.tok`: path to your dataset which contains tokenized lines. See [[Word-Counting]] about .tok file.
- `model-save-path`: learned model will save at this place. Extensions of .w2v and .w2v.em will automatically added to its given value.
- `hidden`: embedding size of words, or number of hidden units of neural network
- `options`: See next section. You can set these values as hash-map.

### Optional parameters

These are parameters used by word2vec learning process.
Inside of a () represents default value of each parameters.

- used by word2vec
  + `window-size`: each target words learn their embedding as predicting their neighbour words within given window-size(`5`)
  + `sample`: threthold of sub-sampling(`1.0e-3`)
  + `negative`: number of items from negative-sampling (`5`)
  + `initial-learning-rate`: initial learning rate (`0.025`)
  + `min-learning-rate`: minimum learning-rate (`0.0001`)
  + `workers`: number of threads (`4`)
  + `interval-ms`: progression is showed continuously with its given value(`60000` = 1 minute)

- and these parameters will pass to word-count function comes from [[Word-Counting]]
  + `min-count`: remove low frequency words (`5`)
  + `wc`: initial word count maps (`{}`)
  + `workers`: same as previous one
  + `interval-ms`: same as previous one

<!--

## Pretrained model

-->
