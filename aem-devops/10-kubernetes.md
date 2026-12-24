# 10 · Kubernetes

**1. Have you worked with Kubernetes?**
> AEM as a Cloud Service runs on Kubernetes, but Adobe operates it. I've worked with its effects, like rolling deployments, immutable code and environment variables, and I've studied how Kubernetes works underneath.

## What Kubernetes is

**2. What is Kubernetes?**
> Kubernetes is a platform that runs containers across a cluster of machines. You declare the desired state, for example three copies of an application, and Kubernetes keeps it that way. That's why it's self-healing and can scale easily.

**3. Explain the Kubernetes architecture.**
> You send the desired state to the API server, which stores it in etcd. The scheduler places each pod on a node, and the kubelet on that node starts the containers. Controllers keep comparing the desired state with the actual state and fix any difference, for example by restarting a failed pod.

**4. What is a container?**
> A packaged application with everything it needs, started from an immutable image.

**5. What does "desired state" mean?**
> You describe what you want running, not the steps to get there. Kubernetes keeps checking and corrects anything that's different.

## Core objects

**6. What is the difference between a pod and a Deployment?**
> A pod is the smallest unit: it runs one or more containers that share a network address. A Deployment manages identical pods: it keeps the right number running and performs rolling updates.

**7. What is a Service and an Ingress?**
> A Service gives a set of pods one stable name and balances traffic across them. An Ingress routes outside traffic by domain and path, and handles TLS.

**8. How do you pass configuration and secrets to pods?**
> Configuration comes from ConfigMaps, and passwords and tokens from Secrets. Namespaces separate environments or teams.

**9. How do Kubernetes objects map to AEM as a Cloud Service?**
> A publish instance with its Dispatcher is like a pod, and the publish farm is like a Deployment. Domain mapping and SSL are like an Ingress, and Cloud Manager environment variables and secrets are like ConfigMaps and Secrets.

## Probes and resource limits

**10. What is the difference between readiness and liveness probes?**
> The readiness probe decides if a pod can receive traffic; if it fails, the pod is taken out of the Service but not restarted. The liveness probe decides if a pod is still alive; if it fails, the container is restarted. Slow-starting apps like AEM also need a startup probe.

**11. What are requests and limits?**
> Requests are used for scheduling: how much CPU and memory a container needs. Limits are the maximum. Above the CPU limit it's slowed down, and above the memory limit it's killed.

**12. What is OOMKilled?**
> The container went above its memory limit and was killed, with exit code 137.

**13. What is the difference between a Java OutOfMemoryError and OOMKilled?**
> A Java OutOfMemoryError is the heap full inside the JVM. OOMKilled is the whole container above its memory limit. For Java, the heap plus native memory must fit inside the container's limit.

## Rolling deployments and AEM

**14. How does a rolling update work?**
> A new pod starts, passes its readiness check, receives traffic, and then an old pod is stopped. This repeats until all pods are new. If the new version never becomes ready, the rollout stops and the old pods keep serving, so users see no downtime.

**15. How is Kubernetes used in AEM as a Cloud Service?**
> Cloud Manager builds an image with our code and the AEM release, and replaces the running instances without downtime. Because code is inside the image, `/apps` can't be changed at runtime. Publish also scales by adding more instances under load.

**16. Why does changing an environment variable restart AEM?**
> Because the configuration is given to the containers when they start, so new values need new containers.

**17. How do you roll back?**
> In Kubernetes, with `kubectl rollout undo`. In AEM as a Cloud Service, by redeploying the previous commit through the pipeline.

**18. Which AEM behaviours from your project does Kubernetes explain?**
> Production deployments through Cloud Manager with no downtime, repository setup like namespaces done through Repoinit in code, and configuration through environment variables.

## Debugging pods

**19. How do you debug a problem in Kubernetes?**
> I start with `kubectl get pods` to see the status and restart count. Then `kubectl describe pod` shows the events, like scheduling problems, image pull errors, failed probes or OOMKilled. I read the logs with `kubectl logs`, and use `--previous` for a container that crashed.

**20. A pod is in CrashLoopBackOff. What do you do?**
> The app starts and crashes repeatedly. I read the logs of the crashed container with `kubectl logs --previous` and check the events with `kubectl describe pod`.

**21. A Service returns 503. What do you check?**
> `kubectl get endpoints`. No endpoints means no pod is ready, so I check the readiness probe.

**22. What do the common pod statuses mean?**
> Pending means it can't be scheduled, usually not enough resources. ImagePullBackOff means the image name or registry credentials are wrong. CrashLoopBackOff means the app keeps crashing. OOMKilled means it hit the memory limit, and 0/1 Ready means the readiness probe is failing.
