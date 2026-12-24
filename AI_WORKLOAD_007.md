Assignment 006 — GitOps Deployment Engineering Report

Date: December 17, 2026 (initial GitOps lifecycle executed October 26, 2026)

Repository: https://github.com/steadyphase/example-gitops

Environment: Local Kubernetes (kind / Docker on Windows)

1. Architecture

Kubernetes cluster provisioning: A local Docker-based kind cluster (gitops-local-control-plane) is provisioned using the tehcyx/kind Terraform provider, wrapped in Terragrunt to enforce dependency ordering.

Argo CD installation and bootstrap: Argo CD is installed via the hashicorp/helm Terraform provider targeting the provisioned kind cluster kubeconfig. Terragrunt's dependencies block ensures Argo CD is installed only after the cluster is ready.

Application discovery and deployment: Argo CD uses the App of Apps pattern. A bootstrap root-app.yaml Application manifest points Argo CD to kubernetes/apps/, which defines http-app. That Application syncs a custom local Helm chart (kubernetes/workloads/http-chart) containing a Deployment and a ClusterIP Service (http-app-http-service).

Responsibility split:

Terraform / Terragrunt: Infrastructure bootstrapping (the kind cluster and the Argo CD Helm release).

Argo CD: Ongoing declarative lifecycle management of all application workloads, Helm releases, Deployments, and Services from Git.

2. Successful Deployment (Baseline HTTP Workload)

Initial state: A healthy HTTP workload deployed via the custom http-chart Helm chart, running 2 replicas of nginx:1.24-alpine with explicit CPU/memory requests and limits, readiness/liveness probes, and a ClusterIP Service exposing port 80.

Git change: Migrated the workload from raw manifests to the custom Helm chart (http-chart) with a dedicated ClusterIP Service, then rectified chart paths so Argo CD synced cleanly.

Evidence:

Git commits:

0f54c4a8af469aadae3b567a3800a9d9614f44bf — feat: migrate to custom helm chart and add service (Mon Oct 26 19:17:47 2026 +0100)

00b56fde33a26bcbdc1733a2b385f833cb2e1042 — Rectify locations. (Mon Oct 26 19:34:03 2026 +0100)

Kubernetes Deployment / Pod & Service status:

NAME                                       READY   STATUS    RESTARTS   AGE
pod/http-app-http-server-5d6854687-4zz5t   1/1     Running   0          4m35s
pod/http-app-http-server-5d6854687-g2lxh   1/1     Running   0          4m35s

NAME                            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/http-app-http-service   ClusterIP   10.96.117.235   <none>        80/TCP    4m35s


3. Failure Experiment

Failure introduced: Updated the image tag in kubernetes/workloads/http-chart/values.yaml to a non-existent tag (nginx:this-tag-is-broken-123).

Expected behavior: Argo CD reconciles the new desired state into Kubernetes, but the kubelet fails to pull the invalid image. Because the Deployment uses a RollingUpdate strategy and the new pod cannot pass its readiness probe, Kubernetes stalls the rollout without terminating the healthy replicas, preserving service availability.

Observed behavior: Argo CD synced the broken configuration and Kubernetes created a new pod (http-app-http-server-dfbbc5b9c-zqlbc), which entered an ErrImagePull / ImagePullBackOff loop. The two existing nginx:1.24-alpine pods remained Running and continued serving HTTP requests.

Evidence:

Failed Git commit: 3331fcd41a9381c52b0bb8772cc09e9ff52f6765 — chore: update nginx image in helm values (Mon Oct 26 19:39:57 2026 +0100)

Kubernetes Events (pod/http-app-http-server-dfbbc5b9c-zqlbc):

Normal   Scheduled  68s                default-scheduler  Successfully assigned default/http-app-http-server-dfbbc5b9c-zqlbc to gitops-local-control-plane
Normal   Pulling    29s (x3 over 68s)  kubelet            Pulling image "nginx:this-tag-is-broken-123"
Warning  Failed     28s (x3 over 67s)  kubelet            Failed to pull image "nginx:this-tag-is-broken-123": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/library/nginx:this-tag-is-broken-123": not found
Warning  Failed     28s (x3 over 67s)  kubelet            Error: ErrImagePull
Normal   BackOff    3s (x4 over 67s)   kubelet            Back-off pulling image "nginx:this-tag-is-broken-123"
Warning  Failed     3s (x4 over 67s)   kubelet            Error: ImagePullBackOff


HTTP service behavior during failure:

$ curl http://localhost:8080
<a href="https://localhost:8080/">Temporary Redirect</a>


Explanation: Argo CD functioned as designed by synchronizing the declared Git state to the Kubernetes API. The rollout halt was enforced by the Kubernetes Deployment controller, which refused to scale down the healthy ReplicaSet while the replacement pod failed to pull and pass readiness checks.

4. Recovery

Recovery method: Executed a Git revert (git revert HEAD --no-edit) and pushed to origin/master, restoring nginx:1.24-alpine in values.yaml.

Observed recovery: Argo CD detected the reverted commit, reconciled the Helm release back to the previous image tag, and Kubernetes terminated the stalling ImagePullBackOff pod while retaining the two healthy replicas.

Evidence:

Recovery commit: 22c181caec67df87b5527378afe690c4cb49d3e6 — Revert "chore: update nginx image in helm values" (Mon Oct 26 19:59:52 2026 +0100)

Restored workload status:

NAME                                   READY   STATUS    RESTARTS   AGE
http-app-http-server-5d6854687-4zz5t   1/1     Running   0          26m
http-app-http-server-5d6854687-g2lxh   1/1     Running   0          26m


HTTP request after recovery:

HTTP/1.1 307 Temporary Redirect
Content-Type: text/html; charset=utf-8
Location: https://localhost:8080/
Date: Mon, 26 Oct 2026 19:01:06 GMT


Recovery duration: The experiment window between the broken commit (19:39:57) and the revert commit (19:59:52) was approximately 20 minutes; exact post-push reconciliation latency was not timed with a stopwatch, though recovery completed within Argo CD's polling cycle.

5. Model Inference Deployment & Verification (ML Workload)

To extend the GitOps pipeline from a static web server to a real ML inference workload, http-chart was updated to deploy Hugging Face text-embeddings-inference (ghcr.io/huggingface/text-embeddings-inference) serving BAAI/bge-small-en-v1.5 on CPU, with 1Gi memory limits and startupProbe, readinessProbe, and livenessProbe targeting /health on port 80.

Debugging & GitOps fix: The initial cpu-1.5 tag failed on startup due to an upstream hf-hub 0.3.2 redirect bug (relative URL without a base). Bumping the image tag in values.yaml to cpu-1.10 and pushing to Git resolved the download error through Argo CD.

Verification Evidence

Inference pod is Running and Ready:

$ kubectl get pods -l app=http-app-http-server -o wide
NAME                                    READY   STATUS    RESTARTS      AGE     IP           NODE                         NOMINATED NODE   READINESS GATES
http-app-http-server-6cb5dbb778-wschs   1/1     Running   5 (72s ago)   2d15h   10.244.0.2   gitops-local-control-plane   <none>           <none>


$ kubectl rollout status deployment/http-app-http-server
deployment "http-app-http-server" successfully rolled out


Kubernetes Service forwards to the inference endpoint:

$ kubectl get svc,endpoints http-app-http-service
NAME                            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/http-app-http-service   ClusterIP   10.96.117.235   <none>        80/TCP    51d

NAME                              ENDPOINTS       AGE
endpoints/http-app-http-service   10.244.0.2:80   51d


Pod logs confirm model download, CPU startup, warm-up, and readiness:

2026-12-17T09:00:23.874883Z  INFO text_embeddings_router: Args { model_id: "BAA*/***-*****-**-v1.5", ..., port: 80, ... }
2026-12-17T09:00:35.995374Z  INFO download_artifacts: Model artifacts downloaded in 11.987463273s
2026-12-17T09:01:05.345740Z  INFO text_embeddings_backend: Model weights downloaded in 28.575960611s
2026-12-17T09:01:05.730222Z  INFO text_embeddings_backend_candle: Starting Bert model on Cpu
2026-12-17T09:01:05.964611Z  INFO text_embeddings_router: Warming up model
2026-12-17T09:01:09.366880Z  INFO text_embeddings_router::http::server: Starting HTTP server: 0.0.0.0:80
2026-12-17T09:01:09.366908Z  INFO text_embeddings_router::http::server: Ready


HTTP inference request returns valid model output:
Executed from inside gitops-local-control-plane against the Service ClusterIP (10.96.117.235:80) to bypass Windows PowerShell JSON-quoting issues:

curl -s -w "\nHTTP: %{http_code} | Time: %{time_total}s\n" \
http://10.96.117.235/embed \
-H "Content-Type: application/json" \
-d '{"inputs":"GitOps inference test"}'


Result: Returned a complete 384-dimensional floating-point embedding vector ([[-0.042730644, 0.008045738, ..., -0.041534245]]) with:

HTTP: 200 | Time: 0.031662s


(Input schema validation was also confirmed earlier when malformed JSON from an unescaped PowerShell kubectl run invocation returned HTTP: 400 — Failed to parse the request body as JSON in 1.7 ms.)

6. Engineering Assessment

What worked as expected?

The GitOps pull model reconciled cluster state directly from Git without manual kubectl apply edits, and Kubernetes RollingUpdate semantics protected application availability during the broken image rollout. Reusing the existing http-chart and ClusterIP Service also allowed a clean pivot to a CPU ML inference server.

What surprised you?

Two practical friction points stood out: Terraform Helm provider syntax strictness during bootstrap, and an upstream hf-hub 0.3.2 download bug in text-embeddings-inference:cpu-1.5 that required upgrading to cpu-1.10. On the client side, Windows PowerShell's argument quoting stripped JSON double quotes when invoking kubectl run, which was resolved by querying the Service ClusterIP from inside the kind node container.

Was the application available during the failure? What evidence supports that conclusion?

Yes. During the ImagePullBackOff failure on http-app-http-server-dfbbc5b9c-zqlbc, the two original pods remained 1/1 Running and curl http://localhost:8080 continued returning a valid HTTP redirect response.

What is one weakness in this implementation that you would address before using it in production?

There is no encrypted secrets management (e.g., SOPS or External Secrets Operator) for sensitive credentials such as Hugging Face tokens or API keys, and model weights are re-downloaded from Hugging Face Hub on every pod restart rather than cached on persistent storage or baked into a vetted internal artifact.

What would be the operational benefit of that improvement, and what trade-off would it introduce?

Adding SOPS/External Secrets and persistent/pre-cached model artifacts eliminates cold-start download failures (such as the transient 1_Pooling/config.json and model.safetensors warnings visible in the pod logs) and keeps credentials safe in Git. The trade-off is additional operational complexity in managing encryption keys, storage volumes, and model artifact lifecycles.

7. Conclusion

The GitOps deployment pipeline, deliberate failure injection (ImagePullBackOff), zero-downtime rollout protection, Git-revert recovery, and end-to-end CPU model inference (BAAI/bge-small-en-v1.5 returning a 384-dimensional embedding vector in 31.7 ms via http-app-http-service) were all demonstrated and verified with genuine cluster outputs.

Unverified / intentionally deferred items:

Automated post-deployment inference gating (e.g., an Argo CD PostSync smoke-test Job) was deferred in favor of manual verification.

In-cluster CoreDNS name resolution (http://http-app-http-service/embed) was verified at the connectivity/400 layer via kubectl run, while the HTTP 200 embedding check targeted the Service ClusterIP (10.96.117.235) directly from the kind node.