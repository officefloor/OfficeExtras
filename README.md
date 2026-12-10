 ![Continuous Integration](https://github.com/officefloor/OfficeExtras/workflows/Continuous%20Integration/badge.svg)
 ![GitHub](https://img.shields.io/github/license/officefloor/OfficeExtras)

# OfficeExtras

Further modules for [OfficeFloor](https://github.com/officefloor/OfficeFloor) that change rarely:
other HTTP servers, serverless platforms, NoSQL datastores, other JPA providers, reactive database
clients and caching.

OfficeExtras depends only on OfficeFloor and is released with the same version. It is maintained on
a best-effort basis. For the framework itself see
[framework.officefloor.net](https://framework.officefloor.net), and for Spring Boot see
[OfficeSpring](https://spring.officefloor.net).


## Using a module

Import the OfficeExtras pom as a BOM. It also brings in the OfficeFloor BOM, so all versions line
up:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>net.officefloor</groupId>
      <artifactId>officeextras</artifactId>
      <version>4.1.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

Then add the modules you need without versions.


## Modules

### HTTP servers

* `officeserver_netty`: Netty HTTP server
* `officeserver_undertow`: Undertow HTTP server
* `officeserver_vertx`: Vert.x HTTP server
* `officevertx`: Vert.x integration

### Serverless platforms

* `officeserver_sam` and `officefloor-sam-maven-plugin`: AWS Serverless Application Model (SAM)
* `officeserver_googlefunction`, `officeserver_googlefunction_test`,
  `officefloor-googlefunction-maven` and `officefloor-googlefunction-maven-plugin`: Google Cloud
  Functions

### Persistence

* `officejdbc_hikari`: Hikari JDBC connection pooling
* `officejdbc_postgresql` and `officejdbc_postgresql_test`: PostgreSQL
* `officejpa_datanucleus`: DataNucleus JPA
* `officejpa_eclipselink`: EclipseLink JPA
* `officejpa_postgresql`: JPA on PostgreSQL
* `officenosql_cosmosdb` (with `_connect` and `_test`): Azure Cosmos DB
* `officenosql_dynamodb` (with `_connect` and `_test`): Amazon DynamoDB
* `officenosql_firestore` (with `_connect` and `_test`): Google Cloud Firestore
* `officenosql_objectify`: Google Cloud Datastore through Objectify
* `officer2dbc`: R2DBC
* `officevertx_sqlclient`: Vert.x SQL client

### Caching

* `officecache` and `officecache_constant`: caching, including constant (static) data


## Tutorials

Each tutorial is a complete, runnable application built in the continuous build.

### Cloud platforms

* [AWS SAM](tutorials/cloud/platforms/AwsSamHttpServer): deploy as an AWS SAM function.
* [Google Cloud Functions](tutorials/cloud/platforms/GoogleFunctionHttpServer): deploy as a Google
  Cloud Function.
* [Azure Web Apps](tutorials/cloud/platforms/AzureWebAppsHttpServer): deploy to Azure Web Apps.

### Cloud datastores

* [DynamoDB](tutorials/cloud/datastores/DynamoDbHttpServer): Amazon DynamoDB as a managed object.
* [Cosmos DB](tutorials/cloud/datastores/CosmosDbHttpServer): Azure Cosmos DB, synchronous client.
* [Async Cosmos DB](tutorials/cloud/datastores/CosmosAsyncDbHttpServer): Azure Cosmos DB,
  asynchronous client.
* [Firestore](tutorials/cloud/datastores/FirestoreHttpServer): Google Cloud Firestore.
* [Objectify](tutorials/cloud/datastores/ObjectifyHttpServer): Google Cloud Datastore through
  Objectify.

### Reactive

* [R2DBC](tutorials/features/reactive/R2dbcHttpServer): reactive relational database access.
* [Vert.x SQL Client](tutorials/features/reactive/VertxSqlClientHttpServer): database access with
  the Vert.x SQL client.

### Infrastructure

* [Constant Cache](tutorials/native/infrastructure/ConstantCacheHttpServer): cache constant values
  to avoid repeated lookups.

Each tutorial's `src/site/apt` page has the narrated explanation.


## Building

The build inherits from the published OfficeFloor root pom, so the matching OfficeFloor version
must be on Maven Central (or installed locally):

```bash
mvn -V -B -e -DskipStress clean install
```

Tests for the datastores need Docker (or the cloud emulators). They are skipped unless the
corresponding `OFFICEFLOOR_*_AVAILABLE` environment variable is set.


## License

[Apache License 2.0](LICENSE.txt)
