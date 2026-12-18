<!--
  Licensed to the Apache Software Foundation (ASF) under one
  or more contributor license agreements.  See the NOTICE file
  distributed with this work for additional information
  regarding copyright ownership.  The ASF licenses this file
  to you under the Apache License, Version 2.0 (the
  "License"); you may not use this file except in compliance
  with the License.  You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

  Unless required by applicable law or agreed to in writing,
  software distributed under the License is distributed on an
  "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
  KIND, either express or implied.  See the License for the
  specific language governing permissions and limitations
  under the License.
-->

# Polaris Benchmarks

Benchmarks for the Polaris service using Gatling.

## Available Benchmarks

- `org.apache.polaris.benchmarks.simulations.CreateTreeDataset`: Creates a test dataset with a specific structure.  It is a write-only workload designed to populate the system for subsequent benchmarks.
- `org.apache.polaris.benchmarks.simulations.DeleteTreeDataset`: Deletes the test dataset created by CreateTreeDataset. Tables are dropped with purge as controlled by the `delete-tree-dataset.purge` configuration (default `false`). When enabled, dropping a table also removes its data and metadata files and requires DROP_WITH_PURGE_ENABLED to be enabled on the server side. Views are always dropped without purge; their metadata purging is governed by the server-side PURGE_VIEW_METADATA_ON_DROP configuration.
- `org.apache.polaris.benchmarks.simulations.ReadTreeDataset`: Performs read-only operations to fetch namespaces, tables, and views.  Some attributes of the objects are also fetched.  This benchmark is intended to be used against a Polaris instance with a pre-existing tree dataset.  It has no side effects on the dataset and can be executed multiple times without any issues.
- `org.apache.polaris.benchmarks.simulations.ReadUpdateTreeDataset`: Performs read and update operations against a Polaris instance populated with a test dataset.  It is a read/write workload that can be used to test the system's ability to handle concurrent read and update operations.  It is not destructive and does not prevent subsequent executions of `ReadTreeDataset` or `ReadUpdateTreeDataset`.
- `org.apache.polaris.benchmarks.simulations.CreateCommits`: Creates table and view commits at configurable rates.  This benchmark is useful for testing the system's ability to handle table and view commits and can be used to generate a history of thousands of commits for both tables and views.
- `org.apache.polaris.benchmarks.simulations.WeightedWorkloadOnTreeDataset`: Performs reads and writes against tables in accordance with the configured distributions. This is useful for testing performance when clients conflict.
- `org.apache.polaris.benchmarks.simulations.RemoteSigning`: Loads tables with S3 remote signing access delegation, then signs read and write requests for objects in those tables, as a query engine would when reading or writing data files. It requires a pre-existing tree dataset in an S3 catalog (see [Remote signing benchmarks](#remote-signing-benchmarks)). It has no side effects on the dataset.

## Parameters

All parameters are configured through the [benchmark-defaults.conf](src/gatling/resources/benchmark-defaults.conf) file located in `src/gatling/resources/`. The configuration uses the [Typesafe Config](https://github.com/lightbend/config) format. The reference configuration file contains default values as well as documentation for each parameter.

### Dataset Structure Parameters

These parameters must be consistent across all benchmarks and are configured under `dataset.tree`:

```hocon
dataset.tree {
  num-catalogs = 1                               # Number of catalogs to create
  namespace-width = 2                            # Width of the namespace tree
  namespace-depth = 4                            # Depth of the namespace tree
  tables-per-namespace = 5                       # Tables per namespace (0 to skip tables)
  views-per-namespace = 3                        # Views per namespace (0 to skip views)
  columns-per-table = 10                         # Columns per table
  columns-per-view = 10                          # Columns per view
  default-base-location = "file:///tmp/polaris"  # Base location for datasets
  namespace-properties = 10                      # Number of properties to add to each namespace
  table-properties = 10                          # Number of properties to add to each table
  view-properties = 10                           # Number of properties to add to each view
  max-tables = -1                                # Cap on total tables (-1 for no cap, 0 for no tables). Must be less than N^(D-1) * tables-per-namespace
  max-views = -1                                 # Cap on total views (-1 for no cap, 0 for no views). Must be less than N^(D-1) * views-per-namespace
  mangle-names = false                           # Whether to replace entity names with MD5 hashes (default: false uses NS_0, T_0, V_0 patterns)
}
```

### Connection Parameters

Connection settings are configured under `http`:

```hocon
http {
  base-url = "http://localhost:8181"  # Service URL
}
```

### Authentication Parameters

Authentication settings are configured under `auth`:

```hocon
auth {
  client-id = null      # Required: OAuth2 client ID
  client-secret = null  # Required: OAuth2 client secret
  max-retries = 10      # Maximum number of retry attempts for authentication failures
  retryable-http-codes = [500]  # HTTP status codes that should trigger a retry
  refresh-interval-seconds = 60  # Refresh interval for the authentication token in seconds
  token-endpoint = "/api/catalog/v1/oauth/tokens"  # Token endpoint, relative to the base URL or absolute (external IdP)
  scope = "PRINCIPAL_ROLE:ALL"  # Scope to request; empty for none
}
```

### Workload Parameters

Workload settings are configured under `workload`:

```hocon
workload {
  read-update-tree-dataset {
    read-write-ratio = 0.8    # Ratio of reads (0.0-1.0)
    update-namespaces = true  # Whether writes include namespace property updates
  }
  remote-signing {
    sign-requests-per-table-load = 1000  # Sign requests issued after each table load
    read-write-ratio = 0.9               # Fraction of sign requests that are reads (0.0-1.0)
    load-model = "open"                  # "open" (fixed arrival rate) or "closed" (fixed concurrency)
    throughput = 1                       # Open model: table loads per second
    concurrent-users = 10                # Closed model: concurrent users
    duration-in-minutes = 5              # Duration of the simulation
    default-region = "us-east-1"         # Region to sign for, if the server does not return one
    principals = []                      # Principals to spread users across (default: auth principal)
  }
}
```

## Configuring the Benchmarks

The benchmark uses [typesafe-config](https://github.com/lightbend/config) for configuration management. Default settings are in `src/gatling/resources/benchmark-defaults.conf`. This file should not be modified directly.

To customize the benchmark settings, create your own `application.conf` file and specify it using the `-Dconfig.file` parameter. Your settings will override the default values.

Example `application.conf`:
```hocon
auth {
  client-id = "your-client-id"
  client-secret = "your-client-secret"
}

http {
  base-url = "http://your-polaris-instance:8181"
}

workload {
  read-update-tree-dataset {
    read-write-ratio = 0.8    # Ratio of reads (0.0-1.0)
    update-namespaces = true  # Whether writes include namespace property updates
  }
}
```

### Example of configuration for using AWS S3 as a catalog store

```hocon
dataset.tree {
  default-base-location = "s3://polaris-demo/benchmarks"
  storage-config-info = "{\"storageType\": \"S3\", \"roleArn\": \"arn:aws:iam::123456789012:role/polaris-demo-role\", \"allowedLocations\": [\"s3://polaris-demo/benchmarks\"], \"region\": \"eu-central-1\"}"
}
```

## Running the Benchmarks

Run benchmarks with your configuration:

```bash
# Dataset creation
make create-dataset-simulation

# Read/Update operations
make read-update-simulation

# Read-only operations
make read-simulation

# Commits creation
make create-commits-simulation

# Weighted workload
make weighted-workload-simulation

# Dataset deletion
make delete-dataset-simulation

# Remote signing
make remote-signing-simulation
```

A message will show the location of the Gatling report:
```
Reports generated in: ./benchmarks/build/reports/gatling/<simulation-name>/index.html
```

![Sample Gatling report](docs/gatling-report.png)

### Example Polaris server startup

For repeated testing and benchmarking purposes it's convenient to have fixed client-ID + client-secret combinations. **The following example is ONLY for testing and benchmarking against an airgapped Polaris instance**

```bash
# Start Polaris with the fixed client-ID/secret admin/admin
# DO NEVER EVER USE THE FOLLOWING FOR ANY NON-AIRGAPPED POLARIS INSTANCE !!
./gradlew :polaris-server:assemble :polaris-server:quarkusAppPartsBuild && java \
  -Dpolaris.bootstrap.credentials=POLARIS,admin,admin \
  -Djava.security.manager=allow \
  -jar runtime/server/build/quarkus-app/quarkus-run.jar
```

With the above you can run the benchmarks using a configuration file with `client-id = "admin"` and `client-secret = "admin"` - meant only for convenience in a fully airgapped system.

### Remote signing benchmarks

The `RemoteSigning` simulation requires:

- A tree dataset created by `CreateTreeDataset` in an S3 catalog. Creating tables writes metadata files, so the storage must be reachable by Polaris. An S3-compatible object store, such as MinIO, can be used. Signing requests does not access the storage.
- A Polaris server that supports S3 remote signing (`X-Iceberg-Access-Delegation: remote-signing`), with remote signing enabled for the catalog. Refer to the documentation of the Polaris version used.
- Data access privileges for the benchmark principal. The `catalog_admin` role of the catalog created by `CreateTreeDataset` only manages metadata, so grant it `CATALOG_MANAGE_CONTENT` once the dataset is created:
  ```bash
  curl -X PUT http://localhost:8181/api/management/v1/catalogs/C_0/catalog-roles/catalog_admin/grants \
    -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
    -d '{"grant": {"type": "catalog", "privilege": "CATALOG_MANAGE_CONTENT"}}'
  ```

Example of configuration for an S3-compatible object store listening on `localhost:9000`, with a bucket named `polaris-benchmarks`:

```hocon
dataset.tree {
  default-base-location = "s3://polaris-benchmarks/benchmarks"
  storage-config-info = "{\"storageType\": \"S3\", \"allowedLocations\": [\"s3://polaris-benchmarks/benchmarks\"], \"endpoint\": \"http://localhost:9000\", \"pathStyleAccess\": true, \"region\": \"us-east-1\"}"
}
```

The corresponding Polaris server configuration, in addition to enabling remote signing, for testing purposes only:

```properties
polaris.features."SUPPORTED_CATALOG_STORAGE_TYPES"=["S3","FILE"]
polaris.storage.aws.access-key=<access-key>
polaris.storage.aws.secret-key=<secret-key>
```

Each simulated user loads a table and then sends `sign-requests-per-table-load` sign requests for random data files of that table. With the open load model, the sign request rate is therefore `throughput` × `sign-requests-per-table-load` per second; this model is suited to measuring latencies at a given load. With the closed load model, `concurrent-users` users run at all times, which is suited to measuring the maximum throughput.

Users can be spread across several principals, listed with their client credentials in `principals`, each user using one of them at random. Each principal needs the privileges described above, through its principal roles. The Gatling report shows table loads (`Load Table with Remote Signing`) and sign requests (`Sign Read Request`, `Sign Write Request`) separately.

The simulation sends back the remote signing properties returned by the table load, as Iceberg clients do, and does not depend on how the server authorizes sign requests. To compare server configurations, run it once per configuration against the same dataset, restarting the server in between.

### Benchmarks results

1. **List all reports**
```bash
make reports-list
```

Ex. output:

```
readtreedataset | 2025-12-04 12:54:33.540 | build/reports/gatling/readtreedataset-20251204125433540/index.html
```

2. **Open the report in browser**
```bash
open build/reports/gatling/readtreedataset-20251204125433540/index.html
```

3. **Clean all reports**
```bash
make reports-clean
```

# Test Dataset

The benchmarks use synthetic procedural datasets that are generated deterministically at runtime. This means that given the same input parameters, the exact same dataset structure will always be generated. This approach allows generating large volumes of test data without having to store it, while ensuring reproducible benchmark results across different runs.

The diagrams below describe the data sets that are used in benchmarks. Note that the benchmark dataset may not cover all Polaris features.

## Generation rules

The dataset has a tree shape. At the root of the tree is a Polaris realm that must exist before the dataset is created.

An arbitrary number of catalogs can be created under the realm. However, only the first catalog (`C_0`) is used for the rest of the dataset.

The namespaces part of the dataset is a complete `N`-ary tree. That is, it starts with a root namespace (by default named `NS_0`) and then, each namespace contains exactly `0` or `N` children namespaces. The width as well as the depth of the namespaces tree are configurable. The total number of namespaces can easily be calculated with the following formulae, where `N` is the tree width and `D` is the total tree depth, including the root:

$$\text{Total number of namespaces} =
\begin{cases}
    \frac{N^{D} - 1}{N - 1} & \mbox{if } N \gt 1 \\
    D & \mbox{if } N = 1
\end{cases}$$

The tables are created under the leaves of the tree. That is, they are put under the namespaces with no child namespace. The number of tables that is created under each leaf namespace is configurable. The total number of tables can easily be calculated with the following formulae, where `N` is the tree width, `D` is the total tree depth, and `T` is the number of tables per leaf namespace:

Total number of tables = *N*<sup>*D* − 1</sup> \* *T*

The views are created alongside the tables. The number of views that is created under each leaf namespace is also configurable. The total number of views can easily be calculated with the following formulae, where `N` is the tree width, `D` is the total tree depth, `V` is the number of views per leaf namespace:

Total number of tables = *N*<sup>*D* − 1</sup> \* *V*

Tables and views are optional. Setting `tables-per-namespace` (or `max-tables`) and/or `views-per-namespace` (or `max-views`) to `0` disables them, and all benchmarks skip the corresponding operations. A namespaces-only dataset is useful to benchmark namespace operations without any object store I/O.

## Binary tree example

The diagram below shows an example of a test dataset with the following properties:

-   Number of catalogs: `3`
-   Namespace tree width (`N`): `2` (a binary tree)
-   Namespace tree depth (`D`): `3`
-   Tables per namespace (`T`): `5`
-   Views per namespace (`V`): `3`

![Binary tree dataset example with width 2, depth 3, and 5 tables per namespace](docs/dataset-shape-2-3-5.svg)

Using the formula from the previous section, we can calculate the total number of namespaces and the total number of tables as follows:

$$\text{Total number of namespaces} = \frac{2^{3} - 1}{2 - 1} = 7$$

Total number of tables = 2<sup>3 − 1</sup> \* 5 = 20

## 10-ary tree example

The diagram below shows an example of a test dataset with the following properties:

-   Number of catalogs: `1`
-   Namespace tree width (`N`): `10`
-   Namespace tree depth (`D`): `2`
-   Tables per namespace (`T`): `3`
-   Views per namespace (`V`): `3`

![10-ary tree dataset example with width 10, depth 2, and 3 tables per namespace](docs/dataset-shape-10-2-3.svg)

Using the formula from the previous section, we can calculate the total number of namespaces and the total number of tables as follows:

$$\text{Total number of namespaces} = \frac{10^{2} - 1}{10 - 1} = 11$$

Total number of tables = 10<sup>2 − 1</sup> \* 3 = 30

## 1-ary tree example

The diagram below shows an example of a test dataset with the following properties:

-   Number of catalogs: `1`
-   Namespace tree width (`N`): `1`
-   Namespace tree depth (`D`): `1000`
-   Tables per namespace (`T`): `7`
-   Views per namespace (`V`): `4`

![1-ary tree dataset example with width 1, depth 1000, and 7 tables per namespace](docs/dataset-shape-1-1000-7.svg)

Using the formula from the previous section, we can calculate the total number of namespaces and the total number of tables as follows:

Total number of namespaces = 1000

Total number of tables = 1<sup>1000 − 1</sup> \* 7 = 7

## Size

The data set size can be adjusted as well. Each namespace is associated with an arbitrary number of dummy properties. Similarly, each table is associated with an arbitrary number of dummy columns and properties.

The diagram below shows sample catalog, namespace and table definition given the following properties:

-   storage-config-info: `{"storageType": "FILE"}`
-   Default base location: `file:///tmp/polaris`
-   Number of namespace properties: `100`
-   Number of columns per table: `999`
-   Number of table properties: `59`

![Dataset size example showing catalog, namespace, and table definitions](docs/dataset-size.svg)

## Entity Naming Conventions

By default, entities are named using simple, predictable patterns:
- **Namespaces**: `NS_0`, `NS_1`, `NS_2`, etc.
- **Tables**: `T_0`, `T_1`, `T_2`, etc.
- **Views**: `V_0`, `V_1`, `V_2`, etc.

When the `mangle-names` configuration parameter is set to `true`, entity names are replaced with MD5 hashes (32 hexadecimal characters) to test compression-unfriendly names and edge cases in name handling. For example:
- `NS_0` becomes `f5a4d86558ed1f7fddec42ce11d8ee3a`
- `T_0` becomes `ab4ffa55f688360e0c12aef543c18351`
- `V_0` becomes `9ef5db61af0c0d69875ff753a249bd2f`

All documentation examples in this file use the default naming pattern for clarity.
