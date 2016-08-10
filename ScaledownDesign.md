This page documents the scale down of brokers.

## Scale down of queues

   * Set terminationGracePeriodSeconds to a higher number to catch most normal cases (maybe 30s, the default, is enough for now).

   * Create an agent that monitors the sets of brokers. Once one is marked for deletion, it immediately connects to it, receives all messages, and pushes them to a different broker in the cluster. An alternative is to create a program that is run in the preStop hook, that connects to the local broker and sends the messages to other brokers (found by asking api server). I think the latter have some advantages of being more isolated for each broker cluster, and also doesn't have to exist all the time like the agent.

   * Modify the startup script of the broker so that it can catch SIGTERM so that the broker does not shut down immediately.

   * Allow router to be stopped by SIGTERM, effectively cutting of traffic to the broker. When design changes so that broker connects to routers, need something that tells broker to remove the connection.

### References

http://kubernetes.io/docs/user-guide/pods/index#termination-of-pods