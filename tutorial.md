# enVector Installation Guide

## Getting Started

<walkthrough-tutorial-duration duration="15"></walkthrough-tutorial-duration>

This tutorial walks you through deploying **enVector** to GKE via the Google Cloud Marketplace, exposing the service for external access, and connecting to it with the SDK.

### What you'll learn

By the end of this tutorial, you will have:

* Subscribed to and deployed enVector from Google Cloud Marketplace
* Verified the deployed workloads
* Exposed the `endpoint` service as a `LoadBalancer`
* Connected to the service using the Python SDK (`pyenvector`)

### Prerequisites

* A Google Cloud project with billing enabled
* The following IAM roles on the project:
    * `roles/container.admin`
    * `roles/iam.serviceAccountUser`
    * `roles/serviceusage.serviceUsageAdmin`

When you're ready, click **Start** to begin.

## Select your project

Choose the GCP project you'll use for this tutorial.

<walkthrough-project-setup></walkthrough-project-setup>

Selected project: <walkthrough-project-id/>

The commands in the following steps will be auto-configured for this project.

## Step 1 — Subscribe on Marketplace

enVector is distributed through the Google Cloud Marketplace. This step happens in a **new browser tab**, not in the Cloud Shell terminal.

### Subscription steps

1. Open the [enVector Marketplace listing](https://console.cloud.google.com/marketplace)
2. Click **Purchase**
3. Confirm the plan and **Select your billing account**
4. Review and accept the **Google Cloud Marketplace Terms of Service** and **Standard EULA**
5. Click **Subscribe**

Once the subscription completes, you'll return to the listing page with **Configure** enabled.

When you're done subscribing, click **Next** to continue.

## Step 2 — Configure the deployment

On the listing page, click **Configure** to open the deployer form.

### Configuration fields

* **Cluster** — Pick an existing GKE cluster, or click **Create a new cluster** to provision one
    * Creating a new cluster requires `roles/container.admin` (see Prerequisites)
* **Namespace** — `default` works fine, or pick a dedicated namespace for isolation
* **App instance name** — Used as a prefix for every Kubernetes object the chart creates (default: `envector-sm-1`)
    * Keep it short; renaming later requires a redeploy
* **Embedded services** — PostgreSQL and MinIO are provisioned automatically. No database/storage fields to fill in.

Review the remaining defaults and click **Deploy**. The Console will switch to the Kubernetes Engine UI and show deployment progress.

Once deployment is in progress, click **Next** to verify it.

## Step 3 — Verify the deployment

Now we'll use the Cloud Shell terminal to check the deployment status.

### Set your variables

First, save your cluster info as environment variables. Replace `<cluster-name>`, `<region>`, and `<namespace>` with your actual values, then run:

```bash
export CLUSTER_NAME=<cluster-name>
export REGION=<region>
export NAMESPACE=<namespace>
```

If you kept the defaults (`default` namespace, `envector-sm-1` instance name):

```bash
export NAMESPACE=default
```

### Get cluster credentials

```bash
gcloud container clusters get-credentials $CLUSTER_NAME \
  --region $REGION --project <walkthrough-project-id/>
```

### Check pod status

```bash
kubectl get pods -n $NAMESPACE
```

You should see the following pods all reach `Running`:

* `endpoint`
* `backend`
* `orchestrator`
* `compute`
* `shaper`
* Embedded PostgreSQL pod (`pg`)
* Embedded MinIO pod (`minio`)

Once all pods are `Running`, click **Next**.

## Step 4 — Expose the endpoint

By default, the `endpoint` Service is created as `ClusterIP`, so it's not reachable from outside the cluster. For evaluation, we'll switch it to `LoadBalancer`.

<walkthrough-info-message>
**Security notice**: The steps below expose the service to any caller that can reach the external IP. enVector query and result payloads are transmitted as homomorphic encryption ciphertext, so wire-level plaintext exposure does not occur — but for anything beyond evaluation, you **must** terminate TLS and add an authentication layer in front (e.g., IAP, API Gateway, Cloud Armor). TLS/auth integration is planned for an upcoming release.
</walkthrough-info-message>

### Locate the endpoint Service

```bash
kubectl get svc -n $NAMESPACE | grep endpoint
```

Save the service name as an environment variable (e.g., `envector-sm-1-envector-chart-endpoint`):

```bash
export SVC_NAME=<service-name>
```

### Patch the Service to LoadBalancer

```bash
kubectl patch svc $SVC_NAME -n $NAMESPACE \
  -p '{"spec":{"type":"LoadBalancer"}}'
```

### Get the external address

Wait a moment until `EXTERNAL-IP` changes from `<pending>` to a real address:

```bash
kubectl get svc $SVC_NAME -n $NAMESPACE
```

Example output:

```
NAME                                    TYPE           CLUSTER-IP   EXTERNAL-IP    PORT(S)
envector-sm-1-envector-chart-endpoint   LoadBalancer   10.0.0.1     34.44.55.66    50050:32040/TCP,8080:32438/TCP
```

* **gRPC endpoint**: `<EXTERNAL-IP>:50050`
* **HTTP health/admin**: `<EXTERNAL-IP>:8080`

Once you have the external IP, click **Next**.

## Step 5 — Connect with the SDK

Use the Jupyter notebooks in the [envector-deployment](https://github.com/heaan/envector-deployment) repository to validate the deployment end to end.

### Initialize the connection

Use the external IP and gRPC port from the previous step:

```python
import pyenvector as ev

ev.init_connect(address="<EXTERNAL-IP>:50050", access_token=None)
```

If you've placed an auth layer in front of the endpoint, pass the `access_token` argument as well. See the [Client SDK reference](https://docs.envector.io) for the full API.

<walkthrough-info-message>
**Tip**: The SDK example notebooks are easier to run on [Google Colab](https://colab.research.google.com) than in Cloud Shell. Colab provides ready-to-use CPU/GPU environments and renders visualizations cleanly.
</walkthrough-info-message>

## Cleanup (optional)

To tear down the deployment after evaluation, follow these steps.

### Delete the application

```bash
kubectl delete application -n $NAMESPACE envector-sm-1
```

The Application controller cascades the deletion through the Helm release — pods, Services, RBAC, and PVCs are all removed.

### Cancel the subscription

To stop further billing, you also need to cancel the subscription itself:

**Marketplace → Your Products & Services → enVector → Cancel subscription**

## You're done 🎉

<walkthrough-conclusion-trophy></walkthrough-conclusion-trophy>

Congratulations! You've successfully deployed enVector and connected to it via the SDK.

### Recommendations

* **Region selection**: Use a GKE region close to where your client workloads run (high-QPS use cases are sensitive to RTT)
* **Moving to production**:
    * TLS: Set up Ingress + cert-manager (see the TLS/HTTPS section of the Helm Chart guide)
    * Authentication: Choose between IAP, API Gateway, or Cloud Armor

### Next steps

* 📖 [Client SDK reference](https://docs.envector.io)
* ⛵ [Helm Chart guide](https://docs.envector.io) (includes TLS / Ingress setup)
* 💬 Support: [docs.envector.io/support](https://docs.envector.io/support) or support@heaan.com
