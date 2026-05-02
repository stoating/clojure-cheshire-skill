# Cheshire Custom Encoders

Custom encoders let you control how arbitrary Java or Clojure types are serialized to JSON.

## The `JSONable` Protocol

Defined in `cheshire.generate`:

```clojure
(defprotocol JSONable
  (to-json [t jg]))
```

Where `jg` is a `com.fasterxml.jackson.core.JsonGenerator`. Custom encoders are registered by extending this protocol for a specific class.

## `add-encoder`

Registers a custom encoder for a class. Affects all subsequent calls globally.

```clojure
(require '[cheshire.generate :refer [add-encoder encode-str remove-encoder]])

;; Encode java.awt.Color as its string representation
(add-encoder java.awt.Color
             (fn [c jg]
               (.writeString jg (str c))))

;; Use the built-in encode-str helper
(add-encoder java.net.URL encode-str)

;; Now encode works with the custom type
(json/encode (java.awt.Color. 255 0 0))
;; => "\"java.awt.Color[r=255,g=0,b=255]\""
```

## `remove-encoder`

Removes a previously registered custom encoder for a class:

```clojure
(remove-encoder java.awt.Color)
```

## Built-in Encoder Helpers

These helper functions in `cheshire.generate` can be passed directly to `add-encoder` or used inside custom encoder bodies:

| Function | Encodes as |
|----------|------------|
| `encode-nil` | `null` |
| `encode-str` | JSON string via `(str obj)` |
| `encode-number` | JSON number (dispatches on numeric type) |
| `encode-long` | JSON number (long) |
| `encode-int` | JSON number (long cast) |
| `encode-ratio` | JSON number (double cast) |
| `encode-seq` | JSON array |
| `encode-date` | JSON string using `*date-format*` |
| `encode-bool` | JSON boolean |
| `encode-named` | JSON string, preserves namespace for qualified keywords (`"ns/name"`) |
| `encode-map` | JSON object |
| `encode-symbol` | JSON string via `(str symbol)` |

All helpers take `[obj ^JsonGenerator jg]` as arguments.

## Writing a Custom Encoder

A custom encoder receives the object and a `JsonGenerator`. Use Jackson's `JsonGenerator` methods directly:

```clojure
(add-encoder my.company.Money
             (fn [^my.company.Money m ^JsonGenerator jg]
               (.writeStartObject jg)
               (.writeNumberField jg "amount" (.getAmount m))
               (.writeStringField jg "currency" (str (.getCurrency m)))
               (.writeEndObject jg)))
```

Common `JsonGenerator` methods:

| Method | Description |
|--------|-------------|
| `.writeString jg s` | Write a JSON string |
| `.writeNumber jg n` | Write a JSON number |
| `.writeBoolean jg b` | Write a JSON boolean |
| `.writeNull jg` | Write `null` |
| `.writeStartObject jg` / `.writeEndObject jg` | Begin/end a JSON object |
| `.writeStartArray jg` / `.writeEndArray jg` | Begin/end a JSON array |
| `.writeFieldName jg name` | Write an object field name |
| `.writeStringField jg name value` | Convenience: field name + string value |
| `.writeNumberField jg name value` | Convenience: field name + number value |

## Replacing Default Encoders

You can override how built-in types encode. For example, to encode keywords with their namespace:

```clojure
(add-encoder clojure.lang.Keyword encode-named)
;; Now :ns/kw encodes as "ns/kw" instead of "kw"
```

## Namespace Notes

From Cheshire 5.0.0 onwards, custom encoding is in `cheshire.core` and `cheshire.generate`. The old `cheshire.custom` namespace is deprecated and no longer needed.

```clojure
;; Correct (5.0.0+)
(ns my.ns
  (:require [cheshire.core :as json]
            [cheshire.generate :refer [add-encoder encode-str remove-encoder]]))

;; Deprecated — do not use
;; (require '[cheshire.custom :as custom])
```
