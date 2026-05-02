# Cheshire Factory Configuration

Cheshire uses Jackson factories to control parsing and generation behavior at a low level. Factories are created once and reused; use dynamic binding to swap them per-thread.

## Factory Namespaces

```clojure
(require '[cheshire.factory :as factory])
```

## Dynamic Factory Vars

Rebind these to use a custom factory within a scope:

| Var | Type | Used by |
|-----|------|---------|
| `factory/*json-factory*` | `JsonFactory` | All JSON encode/decode calls |
| `factory/*smile-factory*` | `SmileFactory` | SMILE encode/decode calls |
| `factory/*cbor-factory*` | `CBORFactory` | CBOR encode/decode calls |

```clojure
(binding [factory/*json-factory*
          (factory/make-json-factory {:allow-non-numeric-numbers true})]
  (json/decode "{\"ratio\": NaN}" true))
;; => {:ratio ##NaN}
```

## Creating Factories

```clojure
(factory/make-json-factory opts)   ;; returns JsonFactory
(factory/make-smile-factory opts)  ;; returns SmileFactory
(factory/make-cbor-factory opts)   ;; returns CBORFactory
```

`opts` is merged with `default-factory-options`. Only provide keys you want to override.

## `default-factory-options`

```clojure
{:auto-close-source false
 :allow-comments false
 :allow-unquoted-field-names false
 :allow-single-quotes false
 :allow-unquoted-control-chars true
 :allow-backslash-escaping false
 :allow-numeric-leading-zeros false
 :allow-non-numeric-numbers false
 :allow-trailing-comma false
 :intern-field-names false
 :canonicalize-field-names false
 :escape-non-ascii false
 :quote-field-names true
 :strict-duplicate-detection false
 ;; Jackson 2.18+ read constraints (JSON only)
 :max-input-document-length nil    ;; no limit
 :max-input-token-count nil        ;; no limit
 :max-input-name-length 50000
 :max-input-nesting-depth 1000
 :max-input-number-length 1000
 :max-input-string-length 20000000
 :max-output-nesting-depth 1000}
```

## Common Factory Recipes

### Allow NaN / Infinity

```clojure
(def lenient-factory
  (factory/make-json-factory {:allow-non-numeric-numbers true}))

(binding [factory/*json-factory* lenient-factory]
  (json/decode "{\"x\": NaN}"))
;; => {"x" ##NaN}
```

### Raise String Size Limit

Default max string length is 20 MB. Raise it for large payloads:

```clojure
(def large-string-factory
  (factory/make-json-factory {:max-input-string-length (* 200 1024 1024)}))
```

### Allow Comments in JSON

```clojure
(def commenting-factory
  (factory/make-json-factory {:allow-comments true}))

(binding [factory/*json-factory* commenting-factory]
  (json/decode "{ /* a comment */ \"key\": 1 }"))
```

### Allow Single Quotes

```clojure
(def single-quote-factory
  (factory/make-json-factory {:allow-single-quotes true}))

(binding [factory/*json-factory* single-quote-factory]
  (json/decode "{'key': 'value'}"))
```

### Strict Duplicate Key Detection

```clojure
(def strict-factory
  (factory/make-json-factory {:strict-duplicate-detection true}))
;; Throws on {"a":1,"a":2}
```

## Default Date Format

```clojure
factory/default-date-format
;; => "yyyy-MM-dd'T'HH:mm:ss'Z'"
```

Used by all encoding calls unless overridden via `:date-format` in opt-map.

## Application-Level Factory Setup

For production apps, create factories once at startup rather than per-request:

```clojure
(ns my.app.json
  (:require [cheshire.core :as json]
            [cheshire.factory :as factory]))

(def ^:private app-factory
  (factory/make-json-factory
    {:allow-non-numeric-numbers true
     :max-input-string-length (* 50 1024 1024)}))

(defn decode [s]
  (binding [factory/*json-factory* app-factory]
    (json/parse-string s true)))

(defn encode [obj]
  (binding [factory/*json-factory* app-factory]
    (json/generate-string obj)))
```
