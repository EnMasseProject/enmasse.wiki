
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

The topic manager component is responsible for tracking subscriptions to topics so that multiple
brokers can be used.
