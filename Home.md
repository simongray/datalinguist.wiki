This is the Wiki for corenlp-clj, a wrapper for Stanford CoreNLP written in idiomatic Clojure.

# Mission
[Stanford CoreNLP](https://stanfordnlp.github.io/CoreNLP/) is a powerful tool for Natural Language Processing, but features a rather clunky design with lots of cruft built up over the years. This library seeks to apply a lighter and more functional style to its API, while still retaining direct use of the data structures found in the Java version. The design is inspired in particular by Rich Hickey's philosophy of [Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy).

A secondary goal of the project is to provide sensible documentation for newcomers to NLP. Stanford CoreNLP is not a beginner-friendly tool, but corenlp-clj aims to be just that while still remaining powerful.

# Usage
````clojure
(ns example-project.core
  (:require [corenlp-clj.core :refer [pipeline prerequisites]]
            [corenlp-clj.annotations :refer [sentences dependencies]]
            [corenlp-clj.semgraph :refer [view]]))

(def nlp (pipeline {"annotators" (prerequisites "depparse")}))

(view (->> "The dependencies of this sentence have been visualised using Graphviz."
           nlp
           sentences
           dependencies
           first))
````
Check out the [dependency graph that was generated](https://raw.githubusercontent.com/simongray/corenlp-clj/master/doc/graphviz_example.png) in this short example. For an introduction to corenlp-clj, please refer to the [tutorial](Tutorial)!

# Current goal
The development of this library is driven right now by my own needs for sensible implementations of CoreNLP functionality related to parts-of-speech and dependency graphs in Chinese. The base pipeline is ready for any kind of annotation work -- all of which can be accessed using a set of common functions -- and I'm working on implementing specific functionality in the semgraph package at the moment.

# Links worth checking out
* https://stanfordnlp.github.io/CoreNLP/other-languages.html