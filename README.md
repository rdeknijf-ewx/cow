# cow

cow

## Deployment

This app is automatically deployed to GKE when changes are pushed to `main`.

### Setup

1. Add `GCP_SA_KEY` secret to this repository with a GCP service account JSON key
2. The service account needs `container.developer` role on the GKE cluster
3. Push to `main` to trigger deployment

## Kubernetes

The app runs in the `default` namespace.

View in Backstage: [Catalog](cow)
