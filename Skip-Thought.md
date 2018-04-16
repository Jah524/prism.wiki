basic usage

- you need training-file looks like following fashion

```
Fist sentence <eos> second sentence <eos> third sentence <eos> and more ...
Clojure is a dialect of the Lisp programming language <eos> Clojure is a general-purpose programming language with an emphasis on functional programming <eos> It runs on the Java virtual machine and the Common Language Runtime <eos> quoted from https://en.wikipedia.org/wiki/Clojure
```

- training file should include some delimiter `<eos>` of a each sentence (you know how the Skip-Thought Vectors works right?)
- each sentence should be tokenized and delimited by whitespaces

### how to get started

``` clojure
(require '[prism.nlp.skip-thought :as st])

(def m (st/make-skip-thought "your-training-path" "your-embedding-path" "model-save-path.st" 200 100 100 :gru {:workers 4 :interval-ms 10000}))

;; get encoder
(def en (st/get-encoder m))

;; get words vector
(st/skip-thought-vector en ["word1" "word2" "word3"]) ; => #vectorz/vector [0.08737680011079421,0.07707453000181463, ...]

;; save and load encoder
(require '[prism.util :as u])
(u/save-model en "output-path.st.encoder")
(def en (u/load-model "output-path.st.encoder"))

```
