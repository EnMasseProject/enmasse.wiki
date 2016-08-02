This document describes the design for supporting topics in EnMasse. Supporting topics in EnMasse is
simple when only 1 broker is used. When multiple brokers are needed, some form of sharding needs to
be in place. There are multiple choices on how to support this:

   1. Use sharding features already implemented by brokers such as Artemis. This is probably the
      simplest and quickest approach, since Artemis already supports sharding by creating clusters.
   2. Add support to the dispatch router or a separate component to manage topics across multiple
      brokers. The advantage of this approach is that other broker implementations would get support for
      topics without much hassle. On the downside, this approach would likely end up us reimplementing much of the logic already existing in i.e. Artemis. or Kafka.

The current approach is 1., because it requires less work. The rest of this document elaborates the
design based on this alternative.

## Discovery

Artemis supports discovery of peer servers using UDP multicast or JGroups. Since we have no control
over IP addresses in EnMasse, and since not all brokers will belong to the same cluster, it cannot
be used. What about with [KUBE-PING](https://github.com/jgroups-extras/jgroups-kubernetes)? JGroups is a way toolkit for creating and connecting clusters, and should be considered for
use in EnMasse.

The alternatives for Artemis seem to be:

   1. Run an agent for each broker cluster that uses kubernetes for discovery, and configures the broker cluster using JGroups or some other mechanism that allows setting up cluster connections from an external process.
   2. Add support to Artemis to use kubernetes service discovery and form cluster connections within.

Some questions that needs to be answered:
* Can JGroups be consumed by Artemis in discovery-groups, but produced by some external process?
