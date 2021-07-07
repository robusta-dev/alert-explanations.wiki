# Alert Explanation
A pod is CPU throttled. It wanted to use the CPU and was blocked due to the pod's CPU limit.

# Recommended Remediation
You should remove this pod's CPU limit entirely. This is safe as long as other pods have somewhat-accurate CPU requests

# Removing a Pod's CPU Limit
[Kubernetes maintainers like Tim Hockin recommend not using CPU limits at all](https://twitter.com/thockin/status/1134193838841401345)

Contrary to common belief, (even if you remove this pod's CPU limit, other pods are still guaranteed the CPU they requested)[https://github.com/kubernetes/community/blob/master/contributors/design-proposals/node/resource-qos.md#compressible-resource-guarantees]. The CPU limit only effects how _spare_ CPU is distributed.

# Why CPU Throttling Can Occur Despite Low CPU Usage
Imagine a pod with a CPU limit of 1000m. The pod does nothing for 10 minutes. Then it uses the CPU nonstop for 200ms on 10 threads. The usage during the burst is equivalent to 2000m (200m * 10 threads) so the pod is over it's limit. On the other hand, the pod had 2000m CPU usage during a 10 minute period so the average CPU usage will be incredibly low.

Disclaimer: the real calculation for throttling is actualy more complex, but the same principle applies.