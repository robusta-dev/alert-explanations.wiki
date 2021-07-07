# Alert Explanation
A pod is CPU throttled. It wanted to use the CPU and was blocked due to the pod's CPU limit.

# Why CPU Throttling Can Occur Despite Low CPU Usage
Imagine a pod with a CPU limit of 1000m. The pod does nothing for 10 minutes. Then it uses the CPU nonstop for 200ms on 10 threads. The usage during the burst is equivalent to 2000m (200m * 10 threads) so the pod is over it's limit. On the other hand, the pod had 2000m CPU usage during a 10 minute period so the average CPU usage will be incredibly low.

Disclaimer: the real calculation for throttling is actualy more complex, but the same principle applies.