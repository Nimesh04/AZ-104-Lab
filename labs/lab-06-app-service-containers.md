# Lab 6: App Service and containers (OLY-007)

**Domain:** 3. Deploy and manage Azure compute resources

## Scenario
Finance wants a web front end with zero-downtime releases (test in staging, then swap), plus quick container hosting: one always-on container and one that scales to zero.

## What I built
- A Linux App Service plan on **Standard S1** (West US 2, the only region where my subscription had S1 quota) and a Web App on it
- A `staging` deployment slot, and a swap from staging to production
- Sticky and non-sticky app settings, to see what moves in a swap
- Manual scale-out to 2 instances and back, plus HTTPS-only and TLS 1.2
- **Azure Container Instances**: a public hello-world container with a DNS label and logs sent to Log Analytics
- A port-mismatch drill: the container exposed 8080 while the app listened on 80
- **Azure Container Apps**: quickstart image, external ingress, min 0 / max 3 replicas, Consumption profile

## What I learned
- You pay for the App Service **plan**, not the apps. Deployment slots need **Standard** or higher.
- In a swap, settings marked **Deployment slot setting** stay with the slot; everything else moves with the app.
- Scale **up** changes the size or tier; scale **out** changes the instance count. Rules-based autoscale works on Standard; the newer automatic scaling needs Premium.
- A **Static Web App** (`Microsoft.Web/staticSites`) isn't an App Service Web App (`Microsoft.Web/sites`). I caught it by reading the template's resource type.
- An app must be in the **same region** as its plan.
- ACI runs a container at a fixed size, billed per second. Restart policies: Always, OnFailure, Never.
- Container Apps can **scale to zero** and keeps **revisions**; scale changes create a new revision. The first request after idle is a cold start.
- A container only answers on the port its app actually listens on.
