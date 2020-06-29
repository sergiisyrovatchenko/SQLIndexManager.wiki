When designing the describe mechanism, the scanning methods used in the solutions of competitors were not explicitly taken as the basis, since they were far from optimal. The main goal of your own describe is to speed up scanning by reducing network and disk waits.

The problem with RedGate is that it uses a very simple approach, when one query produces a list of user tables and views, and after the second query, a list of all indexes within the selected database is returned. Then, in a loop, for each section of the index, a request is sent to determine its size and level of fragmentation. At the end of the scan, indexes that weigh less than the entry threshold are discarded on the client.

The disadvantage of this approach is the large number of requests of the same type and the fact that no checks are made before sending the request whether the current section contains lines to exclude empty sections from scanning.

In addition, the number of requests to the server will be approximately equal to the total number of lines received from sys.partitions. Given that real databases can contain tens of thousands of sections, such an implementation can lead to an impressive number of requests of the same type sent to the server. In conditions when the database is remote, the scanning time will become even longer due to increased network delays for each request, even the simplest one.

The product developed in Devart receives information in one big request and then filters out the excess on the client. It managed to get rid of the main problem with a bunch of similar requests in the example described earlier.

But the disadvantages of this implementation are that no additional parameters are passed to the sys.dm_db_index_physical_stats function, which can limit the scanning of obviously unnecessary indexes. In fact, this leads to unnecessary disk loads during the first scan.

The peculiarity is that the data obtained from sys.dm_db_index_physical_stats is not cached permanently in the buffer pool, so minimizing physical readings when obtaining information about index fragmentation was one of the priority tasks during development.

After several experiments, it turned out to combine the approaches described above and implement the so-called partial describe. First, we form the list of included / excluded list of objects, after that we determine the preliminary size of the indexes in order to filter out too small and too large indexes.

We return to the client only those sections that contain data in order to avoid unnecessary read operations from empty indexes.

Depending on the settings, only those types of indexes are obtained that the user wants to analyze. The current implementation supports work with heaps, cluster and non-cluster B-Tree indexes and columnstores.

In addition, at the initial stage of scanning, various information is obtained on the properties of the index and statistics on its use.

Further, the fragmentation level for small indexes is obtained within the framework of one query, and fragmentation for large indices is deferred after the main query has been executed.

Due to this approach, when generating queries, it was possible to solve the problems with scanning performance that were encountered in competitors' apps.