# Thread-pool configuration findings

The reviewer requested the thread-pool configuration used by the experimental runtime.

## Static runtime inspection

The following configuration keywords were searched recursively under the ServiceMix/Karaf `etc/` directory:

- `maxThreads`
- `minThreads`
- `threadPool`
- `thread.pool`
- `executor`
- `queueSize`
- `poolSize`
- `maxPoolSize`

No matching explicit thread-pool sizing configuration was found.

The inspected `jetty.xml` did not contain an active explicit `QueuedThreadPool`, `maxThreads`, or `minThreads` definition. The alternative `ServerConnector` example in that XML was commented out.

## What can be stated from the collected evidence

No explicit ServiceMix/Karaf or Jetty thread-pool size was identified in the inspected runtime configuration files.

Recommended wording:

> No application-specific or Jetty thread-pool size was explicitly configured in the inspected runtime configuration files; the deployment relied on the threading/executor mechanisms provided by the runtime and communication stack.

## Limitation

The Java source tree of all application bundles was not fully inspected for custom `ExecutorService`, `ThreadPoolExecutor`, or related constructs during this final environment collection. Therefore, this file does not assign a numeric application thread-pool size.
