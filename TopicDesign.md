
This document describes the design for supporting topics in EnMasse.


## Overview

Supporting topics in EnMasse is
simple when only 1 broker is used. When multiple brokers are needed, some form of sharding needs to
be in place. There are multiple choices on how to support this:

   1. Use sharding features already implemented by brokers such as Artemis. This is probably the
      simplest and quickest approach, since Artemis already supports sharding by creating clusters.
      The downside is that clustering will increase the broker complexity and will not solve other
      issues like durable subscriptions.
   2. Add support to the dispatch router or a separate component to manage topics across multiple
      brokers. The advantage of this approach is that other broker implementations would get support for
      topics without too much hassle. We also need to handle durable subscriptions and scale down
      outside of the broker. On the downside, this approach would likely end up us reimplementing much of the logic already existing in i.e. Artemis. or Kafa.

After exploring option 1 in detail, we found that using jgroups with kubernetes support would allow
us to support topics, but that we would still need some external component to handle durable subscriptions
and scale-down. Therefore, option 2 is what will be used by EnMasse.

## Topic Manager

NOTE: This section is in progress, and will probably change rapidly as we flesh out the design.

The topic manager component is responsible for tracking addresses that have multicast (topic) semantics, and ensure that any message produced is sent to all subscriptions. Some alternative approaches:

### Alternative 1 - broker co-located subscriber

In this design, the topic manager acts as a subscriber on the local broker. It keeps a list
of all brokers in the cluster. Once it receives a new message, it publishes it to all the other
brokers in the cluster. Subscribers connected to other brokers will then receive the same message.
To avoid an infinite loop of messages going between two nodes, the message would have to be annotated with a
forwarded flag.

### Alternative 2 - broker co-located 'router'

In this design, a the topic manager is a router (dispatch router if applicable) that runs as the main endpoint
in the broker pod. The topic manager will forward any incoming message to all brokers it knows about. The router would not be part of the global router network, and act only as a router for the 'sub-network'. Durable subscriptions would be handled amongst the network of topic managers for a given cluster.

### Alternative 3 - qpid dispatch supporting topics

In this design, the topic manager is part of qpid dispatch router, and works like alternative 2 and
sends any published message to all brokers on a given topic.

### Alternative X
