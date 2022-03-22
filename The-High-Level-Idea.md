# The problem

Practical machine learning is 90% feature engineering. And feature engineering is difficult because:
1. Typically Data Scientists are the ones exploring the data and decides on how to construct the features, however it's likely some other engineers that have to build the feature engineering pipelines to compute the features in production and deal with its scale and maintenance issues.
2. Even for data engineers building the feature engineering pipeline, it's usually a significant amount of custom work of data processing, including joins, filters, aggregations etc.

What if there is a **declarative** feature engineering framework that allows Data Scientists to specify their feature computations, connect to the data sources and sinks, and put together an end-to-end feature engineering pipeline in the matter of hours? That's what `zhuan` aims to do.


# Configuration

### Define Source Objects
Think of each source object as a table in your source DB or a Kafka topic. Its definition simply involves specifying its name, fields, and their types. In `protobuf` form:

```proto
message User {
   Int64 id = 1;
   String given_name = 2;
   String family_name = 3;
   google.protobuf.Timestamp date_of_birth = 4;
   String status = 29;
   ...
}

message Transaction {
   Int64 id = 1;
   String amount = 2;
   Int64 sender_id = 3;
   Int64 receiver_id = 4;
   google.protobuf.Timestamp event_time = 5;
   String status = 29;
   ...
}
```

### Define Relationships
Think of relationships as instructions on how to `join` an object onto another in a Star Schema fashion. Each relationship requires a root object (i.e. data source), which will be the center of the Star Schema.

In JSON form:
```python
USER_JOIN = {
    "object": "user",
    "relationships": [
        {
            "name": "transactions",
            "from": "transaction",
            "condition": "user.id == transaction.sender_id or user.id == transaction.receiver_id",
            "cardinality": "many"
        }
    ]
}

TRANSACTION_JOIN = {
    "object": "transaction",
    "relationships": [
        {
            "name": "sender",
            "from": "user",
            "localField": "sender_id",
            "foreignField": "id",
            "cardinality": "one"
        },
        {
            "name": "receiver",
            "from": "user",
            "localField": "receiver_id",
            "foreignField": "id",
            "cardinality": "one"
        }
    ]
}
```

### Define Feature Computation
Once the objects and relationships are defined, feature computation can be defined from a root object, as if it has access to the entire Star Schema from that root object.

For example, to define a feature on a "user" object, imagine each user being a nested object such as:
```python
{
   "id": 1,
   "given_name": "John",
   "family_name": "Doe",
   "date_of_birth": "1900-01-01",
   "status": "ACTIVE",
   "transactions": [{ #  key is the name of the relationship, and it's a list because cardinality is 'many'
      "id": 123, "amount": 10000, "sender_id": 1, ...  # one of sender or receiver has to be John - the join condition
   }, {
      "id": 456, "amount": 20000, "receiver_id": 1, ...
   }]
}
```

Then we can define features declaratively:
```python
USER_FEATURES = {
    "object": "user",
    "key": "id",
    "features": [
        {
            "name": "num_transactions",
            "type": "aggregation",
            "filter": "status == 'COMPLETE'",
            "aggregation": "count(id)",
            "source": "transactions"
        }
    ]
}

TRANSACTION_FEATURES = {
    "object": "transaction",
    "key": "id",
    "features": [
        {
            "name": "amount",
            "type": "field",  # top level field
            "source": "amount"
        },
        {
            "name": "sender_account_number",
            "type": "field",  # nested field
            "source": "sender.account_number"
        }
    ]
}
```

# Deployment

With the objects, relationships, and feature computations specified, you just need to wire up an instance of `zhuan` with data source connectors and sink connectors, it will calculate the features based on the data sources and save them into the configured data sink.

### Supported data sources and sinks
- Postgres
- Snowflake
- Kafka
- Redshift

### Note
`zhuan` works particularly well with a data sink set up to be a `feature store`'s offline store. This would allow the features to be readily served in the data pipeline.


