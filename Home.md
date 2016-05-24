Brain dump for now and will split into individual pages.

Direction
------
1. Infrastructure
2. Event store
3. Graph


Infrastructure
---------
Taking a microservice approach to infrastructure design

#### Messaging
* ZeroMQ [19] [26]
* AVRO message format for events [21]
* Storing events in AVRO format
* Using 0mq to communicate to timeless from external processes 

#### Storage
* Currently looking at disk_log in erlang to provide a write-only representation of events [15]

#### Diagnostics

#### Continuous delivery
* Currently thinking of using Chef as continuous delivery [24]
* Using rebar3 for compiling and solution management [25]


Event store
---------


Graph
---------




Notes
---------
* Each node in the graph is a process
* Each node in the graph knows it's relationships
* An event store is the source of truth
* When an event happens, it's thrown into the store and then brought into the nodes

A timeless graph can be initialized with a store
Be able to query through events and graph
* e.g. Who has a decreasing number of friends with cats over the last month? 
* e.g. What is the number of left foot socks without a right sock Joe has for each day over the last year? 

event store is persisted as a log [2]


Journal
Need to be able to partition entries by some type of identifier [5 Building a Scalable Log section]
Use a leader election style ownership of partitions
Leaders can be processes that are scaled when needed
This will be a similar approach to how the graph nodes will work
This means an aggregation process will need to exist
Look at having each leader process manage it's own independent order
Look at batching writes
disk_log in erlang seems to have the binary log and distributed problem solved
				

Sources
---------
1. http://dictionary.reference.com/browse/concatenation
2. http://en.wikipedia.org/wiki/Transaction_log
3. http://www.eecs.harvard.edu/~mdw/proj/seda/
4. http://sourceforge.net/projects/seda/
5. http://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying
6. http://en.wikipedia.org/wiki/Sequence_of_events_recorder
7. http://en.wikipedia.org/wiki/Data_logger
8. http://en.wikipedia.org/wiki/Paxos_(computer_science)
9. http://www.datomic.com/
10. http://science.howstuffworks.com/warp-speed2.htm
11. https://www.youtube.com/watch?v=VYZQxMowBsw
12. http://everythingforever.com/einstein.htm
13. http://en.wikipedia.org/wiki/Atomic_broadcast
14. http://kafka.apache.org/
15. http://erlang.org/doc/man/disk_log.html
16. http://timanovsky.wordpress.com/2009/02/04/correct-implementation-of-fast-server-logging-in-erlang/
17. https://github.com/erlang/otp/blob/master/lib/kernel/test/disk_log_SUITE.erl
18. https://github.com/croland/gen_leader_revival
19. http://zeromq.org/bindings:erlang
20. https://github.com/zeromq/erlzmq2
21. https://avro.apache.org/docs/1.7.7/spec.html
22. https://github.com/SIfoxDevTeam/eavro
23. https://vimeo.com/14010860
24. https://www.chef.io/
25. http://www.rebar3.org/
26. http://zeromq.github.io/erlzmq/
