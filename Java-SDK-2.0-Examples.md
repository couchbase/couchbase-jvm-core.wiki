* [Hello World](#hello-world): Shows a basic get/set hello world.
* [Age Calculator](#age-calculator): Stores and loads users, calculates their average age.
* [N1QL Query](#n1ql-query): Queries beer-sample and counts beers/breweries by grouping them in a stream.

## Hello World
Shows how to connect to the cluster, open the `default` bucket, store a document, read it back out again and finally disconnect from the cluster.

### Sync
```java
Cluster cluster = new CouchbaseCluster();
Bucket bucket = cluster.openBucket().toBlockingObservable().single();

Document doc = JsonDocument.create("hello", JsonObject.empty().put("Hello", "World"));
bucket.upsert(doc).toBlockingObservable().single();

System.out.println(bucket.get("hello").toBlockingObservable().single());

cluster.disconnect().toBlockingObservable().single();
```

### Async Java 8

```java
Cluster cluster = new CouchbaseCluster();
Bucket bucket = cluster.openBucket().toBlockingObservable().single();

Document doc = JsonDocument.create("hello", JsonObject.empty().put("Hello", "World"));
bucket
    .upsert(doc)
    .flatMap(document -> bucket.get("hello"))
    .doOnNext(System.out::println)
    .flatMap(document -> cluster.disconnect())
    .subscribe();
```

### Async Java 6&7
```java
Cluster cluster = new CouchbaseCluster();
Bucket bucket = cluster.openBucket().toBlockingObservable().single();

Document doc = JsonDocument.create("hello", JsonObject.empty().put("Hello", "World"));
bucket
    .upsert(doc)
    .flatMap(new Func1<Document, Observable<JsonDocument>>() {
        @Override
        public Observable<JsonDocument> call(Document document) {
            return bucket.get("hello");
        }
    })
    .doOnNext(new Action1<JsonDocument>() {
        @Override
        public void call(JsonDocument document) {
            System.out.println(document);
        }
     })
    .flatMap(new Func1<JsonDocument, Observable<Boolean>>() {
        @Override
        public Observable<Boolean> call(JsonDocument document) {
            return cluster.disconnect();
        }
    }
    ).subscribe();
```

## Age Calculator
This example shows how 100 documents are inserted (users with random ages). Then they are loaded again and their average age is calculated.

### Sync
```java
// Generate 100 dummy Users with random age
List<JsonDocument> users = new ArrayList<JsonDocument>();
for (int i = 0; i < 100; i++) {
    JsonObject content = JsonObject
        .empty()
        .put("username", "user" + i)
        .put("age", new Random().nextInt(100));
    users.add(JsonDocument.create("user-" + i, content));
}

// Store all 100 users in the bucket.
for (JsonDocument user : users) {
    bucket.upsert(user).toBlockingObservable().single();
}

// Load all 100 users and print the average age.
int sum = 0;
for (JsonDocument user : users) {
    JsonDocument doc = bucket.get(user.id()).toBlockingObservable().single();
    sum += doc.content().getInt("age");
}
System.out.println(sum / 100);
```

### Async Java 8
```java
// Generate 100 dummy Users with random age
List<JsonDocument> users = new ArrayList<JsonDocument>();
for (int i = 0; i < 100; i++) {
    JsonObject content = JsonObject
        .empty()
        .put("username", "user" + i)
        .put("age", new Random().nextInt(100));
    users.add(JsonDocument.create("user-" + i, content));
}

// Store all 100 users in the bucket.
Observable
    .from(users)
    .flatMap(bucket::upsert)
    .toBlockingObservable().last();

// Load all 100 users and print the average age.
Observable
    .from(users)
    .flatMap(user -> bucket.get(user.id()))
    .map(doc -> doc.content().getInt("age"))
    .reduce((accum, age) -> accum + age)
    .subscribe(sum -> System.out.println(sum/100));
```

## N1QL Query
This example shows how to run a N1QL query and split up the results in 2 streams, counting beers and breweries based on the type field in the JSON.

```java
System.setProperty("com.couchbase.client.queryEnabled", "true");

Cluster cluster = new CouchbaseCluster();
Bucket bucket = cluster.openBucket("beer-sample").toBlockingObservable().single();

Observable<QueryResult> query = bucket.query(Query.raw("select * from beer-sample limit 200"));

query
    .filter(result -> result.value().getString("type").equals("beer"))
    .count()
    .subscribe(c -> System.out.println("Number of Beers: " + c));

query
    .filter(result -> result.value().getString("type").equals("brewery"))
    .count()
    .subscribe(c -> System.out.println("Number of Breweries: " + c));
```

Of course you could do this with N1QL directly if you remove the limit like `select type, count(*) as cnt from beer-sample group by type;`.

Btw, you can even make that dynamic by using the Rx `groupBy` operator:

```java
Observable<QueryResult> query = bucket.query(Query.raw("select * from beer-sample limit 200"));

query
    .groupBy(queryResult -> queryResult.value().getString("type"))
    .subscribe(o ->
        o.count().subscribe(c -> System.out.println(o.getKey() + ": " + c))
    );
```

This returns a new `Observable` for each "type" value and then we count each item emitted by that one and print it. Nice, isn't it?