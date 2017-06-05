We often need frequency of words while going through a natural language processing.
So, Prism provides `make-wc` (word-counting) as basic feature.
It reads whole lines of file you specified and counts a word frequency.
The file must contain tokenized lines in any language as showing below.

```example.txt
Clojure is a dialect of Lisp and shares with Lisp the code-as-data philosophy and a powerful macro system
Clojure と は Java 仮想 マシン 上 で 動く Lisp 系　関数 型 言語 で ある
Comme n’importe quel autre Lisp, la syntaxe de Clojure est basée sur les S-expressions
```

And here is a example usage.

```clojure
(use 'prism.util)
(def wc (make-wc "your-path.txt" {:min-count 10 :workers 6}))

;; once finished conting, you can get frequency of words
(get wc "Clojure") ; => 42

```

And you can give optional parameters to the function.
Inside of a () represents default value of each parameters.

- `min-count`: remove low frequency words (`5`)
- `wc`: initial word count maps (`{}`)
- `workers`: number of threads (`4`)
- `interval-ms`: progression is showed continuously with its given value(`60000` = 1 minute)
