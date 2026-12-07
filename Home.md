# fuzzydocs

How [fuzzydocs](https://github.com/CynicDog/fuzzydocs) works, with the numbers the code sets, in this order:

1. [Overview](Overview): a folder opened, a dictionary chosen and a schema loaded, end to end.
2. [Reading documents](Reading-documents): the workers, Office files and the tables in sheets, PDF, OCR and
   SQL.
3. [Search and relevance](Search-and-relevance): terms, keywords, related documents, search, passages and
   the graph.
4. [The meaning space (LSA)](Meaning-space): latent semantic analysis of the folder, the dictionary folded
   in.
5. [Business terms](Business-terms): the dictionary, the built-in one, where a term is found, formulas.
6. [Dictionary principles](Dictionary-principles): lessons on organizing meaning that scales.
7. [Term suggestions](Term-suggestions): what is suggested while a term is put in, and how it was measured
   ([report](Term-suggestions-report)), and how inferred mentions were
   ([report](Term-suggestions-inferred-report)).
8. [Data governance](Data-governance): the schema, the IT meta, the bridge to business terms, personal data
   and masking, the catalog, the semantic model.
9. [Ask and AI](Ask-and-AI): Ask, and the optional AI providers and embedding model.
10. [Keeping](Keeping): what the page keeps in the browser, and what it exports.
11. [The repository (PostgreSQL)](Repository): the server's repository, a dictionary of any shape kept as
    typed tables (no jsonb), its views, revisions, and the API.
12. [Deploying](Deploying): the levels it runs at, the file, a local process, a container, compose and
    Kubernetes (kind, AKS), the repository in PostgreSQL.
