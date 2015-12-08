RDBMS - not scalable
BIGTABLE - accessed by rowKey , column, timestamp

CAP (triangle):
* Consistent
* Available
* Partition tolerant

DYNAMO -> data identified by key ((position) hashed time and data <- location from master)  
       -> buckets/bucket/links/link

Type | Replication/No Sharding | Repl/Sharding | Dynamo
KV | Redis | CoachBase | Riak
Column | | HBASE | Cassandra
Document | CoachDB | MangoDB |
Graph - Neo4j | |


Performance(size) <- KV <- Column <- Document <- Graph <- Complexity


