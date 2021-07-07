# Alert explanation
A pod is CPU throttled. It wanted to use the CPU and was blocked due to the pod's CPU limit.

## [Why CPU throttling can occur despite low CPU usage](#low-cpu)
Imagine a pod with a CPU limit of 1000m which is equivalent to one vCPU. The pod does nothing for 10 minutes. Then it uses the CPU nonstop for 200ms on 10 threads. The usage during the burst is equivalent to 2vCPU (`2vCPU = 2000m = 200m * 10 threads`) for a brief 200ms period of time during which the pod is over it's limit and will be throttled. On the other hand, the pod used 2vCPU for only 200ms out of 10 minute period so the average CPU usage will be incredibly low.

Disclaimer: the real calculation for throttling is actualy more complex, but the same principle applies.

# Recommended remediation
You should remove this pod's CPU limit entirely. This is safe as long as other pods have somewhat-accurate CPU requests

## [Why removing the CPU limit is recommended](#remove-limits)
[Kubernetes maintainers like Tim Hockin recommend not using CPU limits at all](https://twitter.com/thockin/status/1134193838841401345) so that pods are free to use spare CPU instead of letting the CPU stay idle.

Contrary to common belief, [even if you remove this pod's CPU limit, other pods are still guaranteed the CPU they requested](https://github.com/kubernetes/community/blob/master/contributors/design-proposals/node/resource-qos.md#compressible-resource-guarantees). The CPU limit only effects how _spare_ CPU is distributed.

## Additional reading
* https://github.com/kubernetes/community/blob/master/contributors/design-proposals/node/resource-qos.md#compressible-resource-guarantees
* https://www.cockroachlabs.com/docs/stable/kubernetes-performance.html#resource-requests-and-limits
