we are going to point out some major differences between Redis and other database, and how to best use them in practices.

Redis  is an open-source in-memory data structure project implementing a distributed, in-memory key-value database with optional durability.  It supports data structures such as strings, hashes, lists, sets, and sorted sets with range queries.

The biggest advantage of Redis is its in-memory key-value data store. It’s extremely fast and flexible and includes built-in data structures  that it can perform some data operations more efficiently than relational databases like MySQL.

On the other hand, Redis can complement and extend other databases in your ecosystem very well. So in comparison with MySQL, Redis doesn’t act like a replacement but an accommodation for the drawbacks of the traditional MySQL architecture:
1. Read/write speeds of traditional databases are not good enough for session stores.
2. Modifying an existing schema can be complex, which makes it hard to add new features.
3. Replacing the legacy database is often expensive and risky.

Here are the throughput/latency numbers from the 25 million operations workload. The ratio of reads/writes was 50%/50%:
Note: Throughput is plotted against the primary axis (left), while latency is plotted against the secondary axis (right).
Observations during the Workload A run:
* For MongoDB, CPU was saturated by 32 threads onwards. Greater than 300% usage with single-digit idle percentages.
* For Redis, CPU utilization never crossed 95%. So, Redis was consistently performing better than MongoDB while running on a single thread, while MongoDB was saturating all the cores of the machine.
* For Redis, by 64 threads and above, runs failed often with read-timeout exceptions.


The advantages and disadvantages of Redis
Redis is always a good choice if you need simple data to be available quickly. Due to the fact that it makes standard data backups, the read speed is increased: data can be retrieved from different instances. Scaling also works well when using Redis, both horizontally and vertically. If the Redis server’s memory is insufficient, the software has built-in virtual memory management. This stores data on the hard drive. Redis itself is written in C, but there are clients for almost every programming language.


However, if you are working with complex data which requires equally extensive query options, Redis is not the right choice. Generally, data in a key-value store can only be accessed via its keys. In addition, Redis (like other in-memory databases) requires an extremely large amount of memory which can be expensive. You should also expect to provide more memory than the data actually uses.


Which applications is Redis best suited for?
The standard application for Redis is a cache. For example, Twitter uses the database for this purpose. The timeline in this messaging service is implemented using a Redis cache. Basically, the timeline consists of a list which can be quickly retrieved and incrementally extended thanks to Redis.
Redis is also used for other purposes. For example, Redis databases are perfect for messaging services and chat rooms due to their high access speeds. New entries can be displayed in real time. Even lists which must be quickly modified are implemented using Redis.

Summary
Whenever data has to be written and retrieved quickly, Redis offers a good alternative to traditional relational databases. However, if you do not require speed and are looking for a database for more complex tasks, you should stick to the traditional solution.







Redis is a popular and very fast in-memory database structure store primarily used as a cache or a message broker. Being in-memory, it’s the data store of choice when response times trump everything else.
MongoDB is an on-disk document store that provides a JSON interface to data and has a very rich query language. Known for its speed, efficiency, and scalability, it’s currently the most popular NoSQL database used today. However, being an on-disk database, it can’t compare favorably to an in-memory database like Redis in terms of absolute performance.

It’s recommended to use Redis as a frontend layer of the database between MySQL and the application like this:
* Store application data in MySQL as the system of record.
* Store temporary data users engage with as the system of engagement. Most use cases are:
    * Caching: Caching helps applications retrieve data quickly and limit the load on the database server.
    * Session Store: Instead of relying on MySQL-like relational databases to persist session data, a single cluster of Redis on decently sized servers with sufficient RAM can manage thousands of sessions.
    * Real-time Analytics: Gamification through leaderboards, dashboards, polls, messages, counters and other real-time aggregators require constant processing and communication with end-users.
    * Metering: Redis can also help developers cost-effectively manage the load on legacy servers during peak usage times by rate limiting the number of calls applications make every few seconds.
So, in short, Redis helps you access your data faster while collecting data quickly from your users.

