# Public-safe mirror

This repository is a sanitized mirror of k8s-core-releases intended for public use.
It contains Kubernetes deployment definitions and Helmfile configuration for a small self-hosted platform stack.

## What this stack does
This repository manages a collection of applications and supporting services on a Kubernetes cluster using Helmfile. Each release folder represents a component that can be installed, upgraded, or removed as part of the cluster lifecycle.

## How it works
- Helmfile is the entry point for applying the desired state of the cluster.
- The root configuration in [helmfile.yaml](helmfile.yaml) loads the release definitions and environment settings.
- Each release under [releases](releases) defines one service or platform component.
- Values files and templates provide the configuration that Helm renders into Kubernetes manifests.
- The resulting manifests are applied to the cluster to create deployments, services, ingress routes, config maps, and other resources.

## What it manages
This repository typically manages:
- Core platform services such as Argo CD, cert-manager, and ingress/gateway components.
- Home automation and messaging tools such as Home Assistant, Mosquitto, and Zigbee2MQTT.
- Networking and tunnel components such as Cloudflared.
- Namespace and cluster-level application organization.

## Notes
- This is a public-safe mirror, so secrets, private domains, and host-specific values have been replaced with placeholders.
- Review all values before deploying in a real environment.
- Replace placeholder values with your own environment-specific settings.
