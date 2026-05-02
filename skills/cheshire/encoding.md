# Cheshire Encoding

Encoding converts Clojure data structures into JSON (or SMILE/CBOR) bytes or strings.

## Core Encoding Functions

All live in `cheshire.core` (aliased `json` below).

### `generate-string` / `encode`

```clojure
(json/generate-string obj)
(json/generate-string obj opt-map)

;; alias
(json/encode obj)
(json/encode obj opt-map)
```

Returns a `String`. Throws `JsonGenerationException` on failure.

### `generate-stream` / `encode-stream`

```clojure
(json/generate-stream obj writer)
(json/generate-stream obj writer opt-map)
```

Writes JSON to a `java.io.Writer` and returns it. Use with `clojure.java.io/writer`.

```clojure
(json/generate-stream {:a 1} (clojure.java.io/writer "/tmp/out.json"))
```

### `generate-smile` / `encode-smile`

```clojure
(json/generate-smile obj)
(json/generate-smile obj opt-map)
```

Returns a `byte[]` of SMILE-encoded data.

### `generate-cbor`

```clojure
(json/generate-cbor obj)
(json/generate-cbor obj opt-map)
```

Returns a `byte[]` of CBOR-encoded data.

## opt-map Options

All encoding functions accept an optional map as the last argument:

| Key | Type | Description |
|-----|------|-------------|
| `:date-format` | `String` | `SimpleDateFormat` pattern for `Date` objects. Default: `"yyyy-MM-dd'T'HH:mm:ss'Z'"` (UTC) |
| `:pretty` | `true`, map, or `PrettyPrinter` | Enable pretty-printing (see below) |
| `:key-fn` | `fn` | Called on every map key before writing. Receives the key, must return a `String`. |
| `:escape-non-ascii` | `boolean` | Escape non-ASCII characters as `\uXXXX`. Default: `false` |
| `:ex` | `Exception` | Custom exception thrown when an object cannot be encoded |

## Supported Types

Cheshire encodes these types natively (no custom encoder needed):

**Clojure:** maps, vectors, lists, seqs, sets, keywords (qualified and unqualified), strings, booleans, nil, symbols, numbers (Integer, Long, BigInteger, BigInt, BigDecimal, Double, Float, Ratio, Short, Byte, AtomicInteger, AtomicLong), `clojure.lang.PersistentQueue`

**Java:** `java.util.Date`, `java.util.UUID`, `java.sql.Timestamp`, `java.time.Instant`, `java.util.Set`, `java.util.Map`, `java.util.List`, `byte[]` (written as binary)

**Keyword encoding:** unqualified keywords → `"name"`, qualified keywords → `"ns/name"` (when using `encode-named` helper; default encoder strips namespace).

## Pretty Printing

```clojure
;; Simple pretty print
(json/generate-string {:a [1 2 3]} {:pretty true})
;; {
;;   "a" : [ 1, 2, 3 ]
;; }

;; Custom pretty print options
(json/generate-string {:a [1 2 3]}
  {:pretty (json/create-pretty-printer
             (assoc json/default-pretty-print-options
                    :indent-arrays? true))})
```

`default-pretty-print-options`:

```clojure
{:indentation "  "
 :line-break  (System/lineSeparator)
 :indent-arrays? false
 :indent-objects? true
 :before-array-values nil
 :after-array-values nil
 :object-field-value-separator nil}
```

You can also pass a `com.fasterxml.jackson.core.PrettyPrinter` instance directly.

## Key Function

```clojure
;; Uppercase all keys
(json/generate-string {:foo "bar"}
  {:key-fn (fn [k] (.toUpperCase (name k)))})
;; => "{\"FOO\":\"bar\"}"

;; camelCase keys
(json/generate-string {:first-name "Alice"}
  {:key-fn (fn [k] (clojure.string/replace (name k) #"-(\w)" #(str (.toUpperCase (second %1)))))})
```

## Date Encoding

```clojure
;; Default ISO-8601 UTC format
(json/generate-string {:ts (java.util.Date. 0)})
;; => "{\"ts\":\"1970-01-01T00:00:00Z\"}"

;; Custom format
(json/generate-string {:ts (java.util.Date. 0)} {:date-format "yyyy-MM-dd"})
;; => "{\"ts\":\"1970-01-01\"}"
```

`java.time.Instant` is encoded the same way as `Date` (converted via `Date/from`).

## Incremental / Streaming Writes with `with-writer`

For writing multiple objects to the same stream without holding everything in memory:

```clojure
(require '[cheshire.core :as json])
(import '[java.io StringWriter])

(let [sw (StringWriter.)]
  (json/with-writer [sw nil]
    (json/write {:a 1})
    (json/write {:b 2}))
  (str sw))
```

`write` accepts a `:wholeness` option: `:all` (default), `:start`, `:start-inner`, `:end` — for fine-grained control over object/array boundaries.

## Escape Non-ASCII

```clojure
(json/generate-string {:msg "£100"} {:escape-non-ascii true})
;; => "{\"msg\":\"\\u00A3100\"}"
```
