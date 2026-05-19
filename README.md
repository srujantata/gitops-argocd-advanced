# gitops-argocd-advanced

## Overview

`gitops-argocd-advanced` is a comprehensive GitOps platform designed for advanced Kubernetes deployments using ArgoCD, Argo Rollouts, and other tools. This guide covers key features such as ApplicationSets, canary and blue-green deployments, automated image updates, and notifications.

## Key Features

### ApplicationSets
Generate ArgoCD applications for all environments from a template.

apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: my-applicationset
spec:
  generators:
    git:
      repoURL: https://github.com/myorg/myrepo.git
      revision: HEAD
      directory:
        recurse: true
        jsonnetTemplate: |
          local app = import 'app.libsonnet';
          app.main({
            name: .name,
            namespace: .namespace,
            image: .image,
          })
  template:
    metadata:
      name: '{{.name}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/myorg/myrepo.git
        targetRevision: HEAD
        path: 'apps/{{.name}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: {{.namespace}}

### Argo Rollouts Canary Deployment
10%→50%→100% with automated analysis.

apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-rollout
spec:
  replicas: 3
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: {}
        - setWeight: 50
        - pause: {}
        - setWeight: 100

### Argo Rollouts Blue-Green Deployment
Switch traffic, run tests, promote or rollback.

apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-rollout
spec:
  replicas: 3
  strategy:
    blueGreen:
      activeService: my-service-active
      previewService: my-service-preview
      autoPromotionEnabled: false

### ArgoCD Image Updater
Auto-update image tags when Harbor gets new push.

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/myrepo.git
    targetRevision: HEAD
    path: 'apps/my-app'
  destination:
    server: https://kubernetes.default.svc
    namespace: my-namespace
  syncPolicy:
    automated:
      imagePolicy:
        autoSync: true

### ArgoCD Notifications
Slack alerts on sync success/fail/degraded.

apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/myrepo.git
    targetRevision: HEAD
    path: 'apps/my-app'
  destination:
    server: https://kubernetes.default.svc
    namespace: my-namespace
  syncPolicy:
    automated:
      imagePolicy:
        autoSync: true
  notifications:
    - name: slack-sync-success
      resourceRef:
        apiVersion: argoproj.io/v1alpha1
        kind: Application
        name: my-app
      events:
        - sync-succeeded
      receivers:
        - slack-channel

## Architecture Diagram

+-------------------+
|    GitOps Repo    |
+---------+---------+
          |
          v
+---------+---------+
|   ArgoCD  |         |
+---------+---------+
          |
          v
+---------+---------+
| Kubernetes Clusters |
+---------+---------+

## Why Progressive Delivery Matters

Progressive delivery allows for controlled and reliable updates to applications, reducing risk and downtime. It enables teams to validate changes in production-like environments before full rollout.

## Installation Commands

# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Install Argo Rollouts
kubectl apply -k "github.com/argoproj/argo-rollouts/manifests/install?ref=stable"

# Install ApplicationSet Controller
kubectl apply -k "github.com/argoproj/argo-cd/argocd-applicationset/manifests/install?ref=stable"

## Trigger Rollout

kubectl rollout restart deployment/my-deployment

## Monitor Rollouts

kubectl get rollouts
kubectl describe rollout my-rollout

## Skills Demonstrated

- GitOps principles
- ArgoCD configuration
- Argo Rollouts strategies
- Automated image updates
- Notifications and alerts

This README provides a comprehensive overview of the `gitops-argocd-advanced` platform, covering key features, architecture, and practical commands for deployment and monitoring.