we often need frequency of words while going through a natural language processing.
So, Prism provides `make-wc` (word-counting) as basic feature.
It reads `.tok` file you specified and counts a word frequency.
Prism expects .tok files have tokenized word lines with spaces.

Here is a example usage.

```clojure
(use 'prism.util)
(def wc (make-wc your-tok-path {:min-count 10 :workers 6}))

;; once finished conting, you can get frequency of words
(get wc "word1")

```

`your-tok-path`: path to your `.tok` file.
And you can give optional parameters to the function.
Inside of a () represents default value of each parameters.

- `min-count`: remove low frequency words (`5`)
- `wc`: initial word count maps (`{}`)
- `workers`: number of threads (`4`)
- `interval-ms`: progression is showed continuously with its given value(`60000` = 1 minute)
