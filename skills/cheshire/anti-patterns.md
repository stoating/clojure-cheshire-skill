# Cheshire Anti-Patterns

Common mistakes and how to avoid them.

## Encoding

### Using `cheshire.custom` (deprecated)

```clojure
;; Wrong — deprecated since 5.0.0
(require '[cheshire.custom :as custom])
(custom/encode {:a 1})

;; Correct
(require '[cheshire.core :as json])
(json/encode {:a 1})
```

Custom encoding has been merged into `cheshire.core` and `cheshire.generate` since 5.0.0.

### Forgetting that sets encode as arrays

```clojure
(json/encode #{1 2 3})
;; => "[1,3,2]"  — order is not guaranteed
```

Sets become JSON arrays. If the consumer needs a JSON array with guaranteed order, use a sorted collection or convert to a sorted vector first.

### Qualified keywords losing their namespace

```clojure
(json/encode {:ns/key "val"})
;; => "{\"key\":\"val\"}"  — namespace is stripped by default
```

The default encoder calls `(.substring (str k) 1)` which strips the leading `:` but keeps the namespace **only when using `encode-named`**. The default map encoder strips it. To preserve namespaces, register a custom keyword encoder:

```clojure
(require '[cheshire.generate :refer [add-encoder encode-named]])
(add-encoder clojure.lang.Keyword encode-named)

(json/encode {:ns/key "val"})
;; => "{\"ns/key\":\"val\"}"
```

### Mutating `default-pretty-print-options` directly

```clojure
;; Wrong — mutates a shared defonce
(swap! default-pretty-print-options assoc :indent-arrays? true)

;; Correct — create a new map with assoc
(json/generate-string data
  {:pretty (json/create-pretty-printer
             (assoc json/default-pretty-print-options
                    :indent-arrays? true))})
```

### `JsonGenerationException` on unknown types

If you encode a value Cheshire doesn't know how to handle (e.g. a custom Java object, a record without an encoder), you'll get `JsonGenerationException`. Register a custom encoder:

```clojure
(add-encoder MyRecord
             (fn [r jg]
               (.writeString jg (str r))))
```

## Decoding

### Consuming a lazy parse result after the reader is closed

```clojure
;; Wrong — reader closes before the lazy seq is consumed
(let [result (with-open [rdr (clojure.java.io/reader "/tmp/data.json")]
               (json/parsed-seq rdr true))]
  (count result))  ;; throws — reader is closed

;; Correct — realize fully inside with-open
(let [result (with-open [rdr (clojure.java.io/reader "/tmp/data.json")]
               (doall (json/parsed-seq rdr true)))]
  (count result))
```

### Using `parse-string` on a top-level array expecting non-lazy results

```clojure
;; parse-string lazily parses top-level arrays
(type (json/parse-string "[1,2,3]"))
;; => clojure.lang.LazySeq

;; Use parse-string-strict to get a fully realized vector
(type (json/parse-string-strict "[1,2,3]"))
;; => clojure.lang.PersistentVector
```

### Forgetting `*use-bigdecimals?*` binding

```clojure
;; Loses precision silently
(json/parse-string "9999999999999999999.9999")
;; => 1.0E22

;; Preserve precision
(binding [cheshire.parse/*use-bigdecimals?* true]
  (json/parse-string "9999999999999999999.9999"))
;; => 9999999999999999999.9999M
```

### Passing `false` as key-fn expecting keywords

```clojure
;; false means "leave as strings", not "use keywords"
(json/parse-string "{\"a\":1}" false)
;; => {"a" 1}  — strings, not keywords

;; Use true for keywords
(json/parse-string "{\"a\":1}" true)
;; => {:a 1}
```

## Factory / Configuration

### Creating a new factory on every request

```clojure
;; Wrong — factory construction is expensive
(defn decode [s]
  (binding [factory/*json-factory* (factory/make-json-factory {...})]
    (json/parse-string s true)))

;; Correct — build once, reuse
(def ^:private my-factory (factory/make-json-factory {...}))

(defn decode [s]
  (binding [factory/*json-factory* my-factory]
    (json/parse-string s true)))
```

### Using the per-call `:escape-non-ascii` opt when you need it globally

```clojure
;; Works, but opt-map is per-call only
(json/generate-string data {:escape-non-ascii true})

;; For a global default, set it in the factory:
(def ^:private ascii-factory
  (factory/make-json-factory {:escape-non-ascii true}))
```

## Custom Encoders

### Calling `generate` recursively without passing all parameters

When writing a custom encoder that needs to encode nested values, do not call `cheshire.core/encode` inside the encoder — it creates a new generator. Instead use `cheshire.generate/generate` with the existing `JsonGenerator`:

```clojure
(require '[cheshire.generate :as gen])

(add-encoder MyWrapper
             (fn [w ^JsonGenerator jg]
               (.writeStartObject jg)
               (.writeFieldName jg "value")
               (gen/generate jg (:value w)
                             cheshire.factory/default-date-format
                             nil nil)
               (.writeEndObject jg)))
```

### Forgetting `remove-encoder` in tests

Custom encoders are registered globally. If a test adds an encoder, it persists across tests. Clean up:

```clojure
(use-fixtures :each
  (fn [f]
    (f)
    (remove-encoder MyType)))
```
