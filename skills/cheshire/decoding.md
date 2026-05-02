# Cheshire Decoding

Decoding converts JSON (or SMILE/CBOR) into Clojure data structures.

## Core Decoding Functions

All live in `cheshire.core` (aliased `json` below).

### `parse-string` / `decode`

```clojure
(json/parse-string string)                        ;; string keys
(json/parse-string string true)                   ;; keyword keys
(json/parse-string string key-fn)                 ;; custom key coercion
(json/parse-string string key-fn array-coerce-fn) ;; + custom array types

;; alias
(json/decode string)
(json/decode string true)
```

Returns a Clojure map/vector/string/number/boolean/nil. Returns `nil` when passed `nil`.

### `parse-string-strict` / `decode-strict`

Like `parse-string` but does **not** lazily parse top-level arrays. Prefer this when you need to fully realize the result before the parser is closed or reused.

### `parse-stream` / `decode-stream`

```clojure
(json/parse-stream reader)
(json/parse-stream reader true)
(json/parse-stream reader key-fn array-coerce-fn)
```

`reader` must be a `java.io.BufferedReader`. Lazily parses top-level arrays (use `parse-stream-strict` to avoid laziness).

```clojure
(json/parse-stream (clojure.java.io/reader "/tmp/data.json") true)
```

### `parse-stream-strict`

Like `parse-stream` but does not lazily parse top-level arrays.

### `parse-smile` / `decode-smile`

```clojure
(json/parse-smile byte-array)
(json/parse-smile byte-array true)
(json/parse-smile byte-array key-fn array-coerce-fn)
```

Decodes a SMILE-encoded `byte[]`.

### `parse-cbor`

```clojure
(json/parse-cbor byte-array)
(json/parse-cbor byte-array true)
```

Decodes a CBOR-encoded `byte[]`.

## Key Coercion

The second argument to parse functions controls how JSON object keys are mapped to Clojure:

| Value | Behavior |
|-------|----------|
| `nil` or omitted | Keys are strings |
| `true` | Keys are keywords (via `clojure.core/keyword`) |
| `false` | Keys are strings (explicit) |
| `(fn [s] ...)` | Called with the string key, return value used as key |

```clojure
(json/parse-string "{\"foo\":1}")        ;; => {"foo" 1}
(json/parse-string "{\"foo\":1}" true)   ;; => {:foo 1}
(json/parse-string "{\"foo\":1}" #(keyword (.toUpperCase %)))
;; => {:FOO 1}
```

## Array Coercion

The third argument controls what collection type JSON arrays decode into:

```clojure
;; Use sets for a specific field, vectors for everything else
(json/parse-string "{\"tags\":[\"a\",\"b\"],\"ids\":[1,2]}"
                   true
                   (fn [field-name]
                     (if (= field-name "tags") #{} [])))
;; => {:tags #{"a" "b"} :ids [1 2]}
```

The function receives the **field name** (parent key) of the array and must return a transient-capable collection (`#{}` or `[]`).

## Lazy Parsing

### `parsed-seq`

Returns a lazy seq of top-level JSON objects from a reader (one object per parse step):

```clojure
(with-open [rdr (clojure.java.io/reader "/tmp/stream.json")]
  (doall (json/parsed-seq rdr true)))
```

### `parsed-smile-seq`

Same as `parsed-seq` but for SMILE-encoded streams:

```clojure
(json/parsed-smile-seq reader true)
```

**Caution:** The reader must remain open while the lazy seq is being consumed. Use `doall` or wrap in `with-open` carefully.

## BigDecimal Precision

By default, floating-point numbers decode as `Double`. To retain full precision:

```clojure
(require '[cheshire.parse :as parse])

(binding [parse/*use-bigdecimals?* true]
  (json/parse-string "1.000000000000000001"))
;; => 1.000000000000000001M  (BigDecimal)
```

Without the binding:
```clojure
(json/parse-string "1.000000000000000001")
;; => 1.0  (Double, precision lost)
```

Integer overflow is handled automatically — values too large for `Long` are decoded as `BigInteger`.

## Top-level String Values

Top-level JSON strings are valid and parse correctly:

```clojure
(json/parse-string "\"hello\"")
;; => "hello"
```
