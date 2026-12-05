# cloudflared Helm Chart

![Downloads](https://img.shields.io/github/downloads/tonylea/helm-chart-cloudflared/total)

Deploys [cloudflared](https://github.com/cloudflare/cloudflared) for a remotely managed Cloudflare Tunnel, using the official [`cloudflare/cloudflared`](https://hub.docker.com/r/cloudflare/cloudflared) image.

## Values

| Value | Default |
| --- | --- |
| `image.tag` | the chart's `appVersion` |
| `replicas` | `2` |
| `tunnelToken.secretName` | none; required: an existing Secret holding the tunnel token |
| `tunnelToken.secretKey` | `token` |
| `logLevel` | `info` (`debug`, `info`, `warn`, `error` or `fatal`) |
| `logFormat` | `json` (`default` or `json`) |
| `readinessProbe` | `periodSeconds: 10`, `timeoutSeconds: 1`, `failureThreshold: 3` |
| `livenessProbe` | `periodSeconds: 10`, `timeoutSeconds: 1`, `failureThreshold: 3` |
| `resources` | `{}` |
| `serviceMonitor.enabled` | `false` |

## Usage

```sh
kubectl create secret generic cloudflared-token --from-literal=token=<tunnel token>
helm repo add cloudflared https://tonylea.github.io/helm-chart-cloudflared
helm install cloudflared cloudflared/cloudflared --set tunnelToken.secretName=cloudflared-token
```

## Development

Pull requests run:

- `helm lint --strict`, and the rendered chart checked by kubeconform against Kubernetes 1.37, once per `ci/*-values.yaml`.
- helm-unittest's tests in `tests/`.

Commits follow Conventional Commits.
Releases are versioned and tagged automatically from `main`, and published to the Helm repository on this repo's GitHub Pages.
