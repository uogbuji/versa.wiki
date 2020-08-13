Versa 2 is more explicitly node/edge organized

# Data model

## string

## IRI

[RFC 3987](https://tools.ietf.org/html/rfc3987)

## sequence (can be empty)

## node (AKA vertex, AKA resource)

* id (iri)
* properties (sequence)
* edges (sequence)

## edge

* label (iri)
* targets (sequence of node)
* properties (sequence)

## property

* label (iri)
* values (sequence of string or node)
* properties (sequence)

Yes this implies an unlimited nesting of properties

# Examples in literate format

```
<!--- Based on example at http://schema.org/CreativeWork -->

# 

* node-base: http://example.org/classics/
* schema: http://schema.org/

# things-fall-apart [Book]

<!--- properties and edges listed together. It's the <> syntax that makes it an edge -->

* name: Things Fall Apart
* image: things-fall-apart-book-cover.jpg
* isbn: 0316769487
* aggregateRating: 4
    * reviewCount: 3077
* offers: $6.99
    * price: 6.99
    * priceCurrency: USD
    * availability: <InStock>
* numberOfPages: 224
* publisher: Little, Brown, and Company
* datePublished: 2006-05-04
* author: <chinua-achebe>
* bookFormat: <Paperback>
```

If a string literally starts with a < you can double it << to escape

# History

* Versa 0, early 2000s, path-oriented RDF query language
* Versa 1, 2010s, Graph data model, API, query language, Markdown-based representation, transformation pipeline

