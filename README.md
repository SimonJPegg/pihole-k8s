# pihole-k8s

Pi-hole v6 Helm chart with TOML config.  This is intended for use on my homelab, but feel free to use it if it works for you.

## Install

```bash
helm install pihole oci://ghcr.io/simonjpegg/charts/pihole -f values.yaml
```

Or from source:

```bash
helm install pihole ./charts/pihole -f values.yaml
```

## Configuration

Everything lives in `values.yaml`. The `pihole.config` section maps directly to the TOML structure. Set what you need, Pi-hole uses defaults for the rest.

Local DNS records go in `pihole.config.dns.hosts`:

```yaml
pihole:
  config:
    dns:
      hosts:
        - "192.168.0.7 srv1.lan"
        - "192.168.0.1 hub.lan"
```

## Release

Tag `vX.Y.Z`. GitHub Actions packages and pushes to GHCR.
