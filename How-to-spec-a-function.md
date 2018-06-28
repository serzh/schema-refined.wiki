TODO: Handle generics in list refinements

TODO: How to spec `fn` as the argument (e.g. filter, map)

So you want to spec a function. This is easy, just specify Input and Output schema and you're done:

```clojure
(defn filter-by-status [profiles status]
 (filter #(= status (:status %)) profiles))

(def StatusEnum (s/enum "active" "inactive"))

(def FilterByStatusSchema (r/Fn [Profile] StatusEnum -> [Profile]))

(s/check FilterByStatusSchema (r/invoke filter-by-status [active not-active] "active")) ;; => nil

(s/check FilterByStatusSchema (r/invoke filter-by-status [active not-active] "paused")) ;; => error
```

That's good, but if you look more careful at the type definition for `filter-by-status` you'll see that it is not so much specific about behaviour of the function. For example, this functions also pass the schema check:

```clojure
(defn filter-by-status [profiles status] profiles)

(defn filter-by-status [profiles status] (concat profiles profiles))
```

So you need a way to specify a behaviour of a function:
* The output of a function is always a subset of input `profiles`
* All `profiles` in output has status equals to the status at the input 

It is clear that this behaviours are in fact a functions from the input values to the output schema:

```clojure
;; The output of a function is always a subset of input `profiles`
(defn is-a-subset [{:keys [profiles status]} o]
 (r/refine o #(set/subset? % (set profiles))))

;; All profiles in output has status equals to the status at the input 
(defn should-have-a-specific-status [{:keys [profiles status]} o]
 (r/refine o (r/ForAll #(= (:status %) status))))
```

As you can see this behaviours is defined as `refinements` for the output schema. It turns out that every behaviour can be defined through `refinement` process. The resulting schema from behaviour will *always* be a subset of the original `output` schema.

To illustrate this you can imagine a function as a path from input to different outputs, like a tree. So when you define your output, you define it as a "sum" type over all pathes your code can get. But when you define schema for your behaviour your are just narrowing this sum type to some subset of return values or event just one return value.

TODO: Add illustration here

Here how you can do it with `schema-refined`:

TODO: add examples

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