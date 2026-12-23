# Linked Data Sample Application

This application browses [DBLP](https://dblp.org), the open computer science bibliography, live via its public
[SPARQL endpoint](https://sparql.dblp.org). It shows how Dashjoin works with an RDF database it can only read:

* 9 million publications, 4 million people, and their journals, conferences and institutions become linked tables
* the full text search of the toolbar finds people, papers and conferences
* the dashboard and the record pages run SPARQL queries, e.g. the co-authors of a person or the trend of a topic

Earlier versions of this application used DBpedia.

It is built on the [Dashjoin platform](https://github.com/dashjoin/platform):
Build the software you need with AI, on an open ontology of your data. Verifiable agentic engineering, open source.

## Getting Started with Docker

DBLP is accessed by the [RDF4J driver](https://github.com/dashjoin/platform/tree/master/dashjoin-rdf4j), which runs in its own container.
Start the driver first:

```
docker run --name rdf4j -p 8082:8082 \
  -e DASHJOIN_DATABASE_MODE=client \
  -e DASHJOIN_DATABASE_ENDPOINT=https://sparql.dblp.org/sparql \
  -e DASHJOIN_DATABASE_HINTS=https://raw.githubusercontent.com/dashjoin/dbpedia/main/hints.ttl \
  -e DASHJOIN_DATABASE_LANGUAGE=en \
  dashjoin/rdf4j
```

Then start the platform, which installs this application from GitHub:

```
docker run --name dashjoin -p 8080:8080 \
  --add-host=host.docker.internal:host-gateway \
  -e DJ_ADMIN_PASS=djdjdj \
  -e DASHJOIN_HOME=dblp \
  -e DASHJOIN_APPURL=https://github.com/dashjoin/dbpedia \
  dashjoin/platform
```

Open http://localhost:8080 and log in with user admin and password djdjdj.

## How it works

* The driver reads the [ontology of DBLP](https://dblp.org/rdf/schema) from the endpoint and turns its classes and properties into tables, columns and links
* [hints.ttl](hints.ttl) adds what the ontology does not define, e.g. nicer titles and which columns have a single value.
  See the [documentation of the driver](https://github.com/dashjoin/platform/tree/master/dashjoin-rdf4j#ontology)
* [model/dj-database](model/dj-database) contains the connection to the driver and the layouts of the table and record pages
* [model/page/Ontology.json](model/page/Ontology.json) shows the ontology as a diagram. The hints make its classes and properties tables, too.
  The page can also edit an ontology, but the endpoint of DBLP is read-only
* [model/dj-query-catalog](model/dj-query-catalog) contains the SPARQL queries used on the pages
* [model/dj-config/database-search-query.json](model/dj-config/database-search-query.json) makes the toolbar search use the query `search`

Search finds whole words. Add a * to find words starting with a text, e.g. `knut*`.
This uses the full text index of [QLever](https://github.com/ad-freiburg/qlever), the database behind the DBLP endpoint (prefix `ql:`).
Other SPARQL endpoints need different queries for the search and the topic trend.

The data is provided by [DBLP](https://dblp.org).
