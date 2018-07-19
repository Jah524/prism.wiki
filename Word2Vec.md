Word2vec provides word representation by computing word co-occurance.
Prism provides word2vec using skip-gram with negative-sampling.
Here is a basic usage.

```clojure
(require '[prism.nlp.word2vec :as w2v])

(def model (w2v/make-word2vec "your-training-path.txt" "model-save-path.w2v" 100 {:workers 2}))
```

Above exmaple specifies hidden size as 100 and learn `your-training-path.txt` with 6 workers as options, see Parameters section of this page for more details.
`your-training-file.txt` should have tokenized lines, you can find [[Word-Counting]] for more details.
Once learning finished, you can see learned model at "models-save-path" and embeddings also generated with extentaion `.em`.
Note, embeddings were l2-normalized automatically.

You can use learned word-embedding as following steps.

```clojure
(require '[prism.util :as util])
(def em (util/load-model "your-save-path.w2v.em"))
(get em "word") => #vectorz/vector [0.06990837345068174,-0.09570045605373989 ....]

```

## Work on embeddings

- get similarity between words

```clojure

(util/similarity (get em "word1") (get em "word2")) => 0.03489215427695168

```

## Arguments of `make-word2vec`

- `your-trainig-path.txt`: path to your dataset which contains tokenized lines. See [[Word-Counting]] about .txt file.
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



## Pretrained model


### English

#### [1 Billion Word Language Model Benchmark](http://www.statmt.org/lm-benchmark/)

- [200  hidden embedding](https://s3.amazonaws.com/prism-archive/pretrained-model/1-billion-word-language-modeling-benchmark_200h_ns5_min10.w2v.em)
- [500  hidden embedding](https://s3.amazonaws.com/prism-archive/pretrained-model/1-billion-word-language-modeling-benchmark_500h_ns5_min10.w2v.em)
- [1000 hidden embedding](https://s3.amazonaws.com/prism-archive/pretrained-model/1-billion-word-language-modeling-benchmark_1000h_ns5_min10.w2v.em)

### Japanese

#### from tweets

- [200  hidden](https://s3.amazonaws.com/prism-archive/pretrained-model/twitter_Japanese_ver1_200h_ns5_min20.w2v.em)
- [500  hidden](https://s3.amazonaws.com/prism-archive/pretrained-model/twitter_Japanese_ver1_500h_ns5_min20.w2v.em)
- [1000 hidden](https://s3.amazonaws.com/prism-archive/pretrained-model/twitter_Japanese_ver1_1000h_ns5_min20.w2v.em)
