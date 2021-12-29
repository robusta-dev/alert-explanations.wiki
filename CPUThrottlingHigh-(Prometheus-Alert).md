# Alert explanation
A pod is CPU throttled. It wanted to use the CPU and was blocked due to the pod's CPU limit.

## Special Cases
[If this occurs on `metrics-server` then see this page.](https://github.com/robusta-dev/alert-explanations/wiki/CPUThrottlingHigh-on-metrics-server-(Prometheus-alert))

## Why CPU throttling can occur despite low CPU usage <sup><sup><sub><a name="low-cpu" href="#low-cpu">permalink</a></sub></sup></sup> 
Imagine a pod with a CPU limit of 100m which is equivalent to 1/10 vCPU. The pod does nothing for 10 minutes. Then it uses the CPU nonstop for 200ms. The usage during the burst is equivalent to 2/10 vCPU, hence the pod is over it's limit and will be throttled. On the other hand, the average CPU usage will be incredibly low. The burst is so small (200 milliseconds) that it wont show up in any graphs.

# Recommended remediation
You should remove this pod's CPU limit entirely. This is safe as long as all your pods have somewhat-accurate CPU requests including this pod.

## When removing the CPU limit is recommended  <sup><sup><sub><a name="no-limits" href="#no-limits">permalink</a></sub></sup></sup> 
As long as your pod has a CPU request, [Kubernetes maintainers like Tim Hockin recommend not using limits at all](https://twitter.com/thockin/status/1134193838841401345). This way pods are free to use spare CPU instead of letting the CPU stay idle.

Contrary to common belief, [even if you remove this pod's CPU limit, other pods are still guaranteed the CPU they requested](https://github.com/kubernetes/community/blob/master/contributors/design-proposals/node/resource-qos.md#compressible-resource-guarantees). The CPU limit only effects how _spare_ CPU is distributed.

## When removing the CPU limit is *not* recommended <sup><sup><sub><a name="dont-remove-limits" href="#dont-remove-limits">permalink</a></sub></sup></sup> 
Don't remove the limit if other pods on the node have no CPU request or have CPU requests far below their actual usage. In that scenario, those pods are living off the node's spare CPU. Removing the limit will let the alerting pod use up that spare CPU capacity.

## Remediating this alert without removing limits
If you prefer not to remove a pod's CPU limit, you can increase the limit instead. This will prevent CPU throttling by giving the pod more access to spare CPU. Alternatively, you can increase the alert threshold if you don't care if the pod is somewhat starved for CPU.

## Automating this alert
If you use [Robusta](https://docs.robusta.dev/master/), this alert is analyzed out of the box. Robusta will give you the same conclusion you would reach by reading this page and analyzing it yourself.

## Additional reading
* https://github.com/kubernetes/community/blob/master/contributors/design-proposals/node/resource-qos.md#compressible-resource-guarantees
* https://www.cockroachlabs.com/docs/stable/kubernetes-performance.html#resource-requests-and-limits
