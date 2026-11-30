# Results

```text
| Query | Keyword rank | Semantic rank |
|---|---|---|
| my redis cache keeps showing old data | 8 | 1 |
| how do I add semantic search to a table I already have | miss | 2 |
| redis or memcached for caching | 1 | 2 |
| why did my query get slower after I added an index | miss | 1 |
| what does ACID actually guarantee | 2 | 1 |
| how do I keep my postgres online while changing the schema | 6 | 3 |
| my background jobs stop after every deploy | miss | 2 |
| how do I let my database accept more writes per second | 4 | 1 |
| sql or nosql for a new product | 1 | 3 |
| why does my redis memory keep climbing | miss | 2 |
| **Summary** | **MRR 0.30 · Recall@10 0.60** | **MRR 0.67 · Recall@10 1.00** |
```

## Findings

Semantic search is clearly better overall: MRR 0.67 vs 0.30 and Recall@10 1.00 vs 0.60, so it finds the right post for every query and usually ranks it first or second.
Keyword search won on "redis or memcached for caching" (rank 1 vs 2) and "sql or nosql for a new product" (rank 1 vs 3). Both are short comparative queries that use the exact terms found in the post titles ("Redis", "Memcached", "SQL", "NoSQL").
Semantic search won on everything else, especially the symptom-style queries like "my background jobs stop after every deploy", "why did my query get slower after I added an index" and "why does my redis memory keep climbing", where the user's words differ from the post's words and keyword search missed completely.
A team would still keep keyword search because it wins on exact-term and named-technology queries, so combining both (hybrid search) gets the strengths of each.
