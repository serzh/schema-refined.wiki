TODO:
Handle generics in list refinements

So you want to spec a function. This is easy, just specify Input and Output schema and you're done:

```clojure
(def IncSchema (r/Fn s/Num s/Num))

(s/check IncSchema (r/invoke inc 1)) ;; => nil

(s/check IncSchema (r/invoke inc "2")) ;; => error

(s/check IncSchema (r/invoke str 1)) ;; => error
```

But what if you want to specify the behaviour of the function? Let's say, you want to specify that inc function should always add 1 to it's argument. Or you want to specify that return of conj should always be longer than argument by one, and the last item of return must equal to the second item.

```clojure
(def ConjSchema (r/Fn (r/ListOf s/Any) s/Any (r/NotEmptyListOf s/Any)))

(defn conj2 [xs x]
  (conj xs (last xs)))

(s/check ConjSchema (r/invoke conj2 [1 2] 3))
```

If you have specified and `input` and `output` schemas it turns out that this invariant are just restriction on the `output` schema given the input values. Let's look at it with `conj`. `conj` invariant will look like this:

```clojure
(def conj-inv (fn [{:keys [xs x] :as inputs}]
                (r/refine Output
                          (s/And (r/BoundedListOf s/Any (inc (count xs)))
                                 (r/Last (s/eq x)))))
```
We see that refined Output is a subset of original Output. If we could visualize it, we'll see that the original schema without invariant is just a sum over outputs from all branches in the function. And invariant is just a way to select subset or 1 branch from that list. And this is waht refinement means!

```clojure
(def ConjSchema2 (s/Fn (r/ListOf s/Any) s/Any (r/NotEmptyListOf s/Any) :invariant conj-inv))

;; TODO: examples
```

## Composition
Say, you have defined some invariant but how can you reuse them or compose them. Invariants are just a function and you can compose them same:

```clojure
(def WithType (fn [{:keys [messages type]} o]
               (r/refine o
                         (r/ForAll message in messages: message.type == type))))


(def WithAuthor (fn [{:keys [messages author]} o]
                 (r/refine o
                           (r/ForAll message in messages: message.author == author))))

(def WithAuthorAndType (fn [{:keys [messages author] :as args} o]
                        (->> o
                             (WithType args)
                             (WithAuthor args))))
```