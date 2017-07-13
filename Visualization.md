# Visualize your word embeddings

Let's visualize your embeddings.
You can also try out a pretrained model at bottom of [this page](https://github.com/Jah524/prism/wiki/Word2Vec)


## Launch tool

1. launch server

- on your console

```
git clone https://github.com/Jah524/prism.git
lein run -m server.handler word2vec `path-to-your-embedding` --port 3003
```

2. go to 127.0.1.1:3003 on your browser

Now you can see visuallization tool

## How to use

### Items

First you put together items you want visualize.
Next give them by text file or manually input.
You can try to use [example.txt](https://s3.amazonaws.com/prism-archive/source/example.txt) (body has took from [clojure.org](https://clojure.org/)).

### t-sne parameters

We use t-sne for dimension reduction to visualize.
Perplexity and iteration are needed at least.
The perplexity should not too much bigger or smaller, and iterations also should not be too small.
You can get to know more about parameters in [T-SNE-Java](https://github.com/lejon/T-SNE-Java).

You ready?
Then you just put green button below.

### Result

You might get result figure top of the page.
Keep in mind we use t-sne(non-deterministic) so that a result is different by trials.
When something doesn't work, check your messages on console.

Note, we use [plotly](https://github.com/plotly/plotly.js) for visuallization.
