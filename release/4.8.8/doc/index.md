# Hello, Carrot2!

Carrot2 is a programming library for clustering text. It can automatically discover groups of related documents and label them with short key terms or phrases.

Carrot2 can, for example, organize search results into groups like these:

![Search results (snippets) and clusters discovered from them, light theme.](/assets/apidocs/img/2Y8dDMiPrs-1694.png) ![Search results (snippets) and clusters discovered from them, dark theme.](/assets/apidocs/img/Y2ob_0sTuM-1694.png)

Search result titles and snippets (on the left) for query "salsa" and corresponding cluster labels (right).

## What's in the box

Carrot2 provides a common infrastructure and a number of algorithms for [clustering](https://en.wikipedia.org/wiki/Cluster_analysis) of text. Out of the box, the Carrot2 distribution comes with:

-   the [Java API](/java-api-basics/) and several [clustering algorithm implementations](/choosing-clustering-algorithm/),
-   the [REST service](/rest-api-basics/) for mash-ups or integration with languages other than Java,
-   the [Search Results Clustering](/getting-started/#demo-applications) demo application,
-   the [Clustering Workbench](/getting-started/#clustering-your-own-data) application for more advanced users,
-   code snippets and examples for reuse in your code.

Additionally, several downstream projects provide integration between Carrot2 and popular document retrieval services:

-   [Apache Solr](https://solr.apache.org) has [built-in support](https://solr.apache.org/guide/8_7/result-clustering.html) for clustering search results via Carrot2 algorithms (versions up to Solr 8.7 and starting with Solr 9),
-   [elasticsearch-carrot2](https://github.com/carrot2/elasticsearch-carrot2) plugin provides search results clustering for [Elasticsearch](https://github.com/elastic/elasticsearch).
