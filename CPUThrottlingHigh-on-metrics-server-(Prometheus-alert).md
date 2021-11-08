# Disambiguation
This is a special case of the [general CPUThrottlingHigh alert](https://github.com/robusta-dev/alert-explanations/wiki/CPUThrottlingHigh-(Prometheus-Alert)). This page only deals with occurences of the alert on the metrics-server deployment. When the alert occurs elsewhere, see the general case.

# Alert explanation
The default CPU limits for metrics-server are too low resulting in CPU starvation. This is a real issue which should be fixed by increasing the CPU limits, however CPU limits cannot be increased for metrics-server the normal. (metrics-server dynamically updates its CPU limits using [Kubernetes addon-resizer](https://github.com/kubernetes/autoscaler/blob/master/addon-resizer/README.md).)

# Recommended Remediation
**metrics-server does not respect normal CPU limits**. To fix this issue, increase the `--cpu` parameter for the `metrics-server-nanny` container. See line in bold below. A good value for most clusters is 100m.

<pre><code>
apiVersion: apps/v1
kind: Deployment
metadata:
  name: metrics-server-v0.3.6
  namespace: kube-system
spec:
  template:
    spec:
      containers:
        ...
        - command:
            - /pod_nanny
            - '--config-dir=/etc/config'
            <strong>- '--cpu=40m'</strong>
            - '--extra-cpu=0.5m'
            - '--memory=35Mi'
            - '--extra-memory=4Mi'
            - '--threshold=5'
            - '--deployment=metrics-server-v0.3.6'
            - '--container=metrics-server'
            - '--poll-period=300000'
            - '--estimator=exponential'
            - '--scale-down-delay=24h'
            - '--minClusterSize=5'
            - '--use-metrics=true'
          image: 'gke.gcr.io/addon-resizer:1.8.11-gke.0'
          name: metrics-server-nanny
</code></pre>
