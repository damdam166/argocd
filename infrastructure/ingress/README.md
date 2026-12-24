# Ingress

Using Traefik, alongside Cilium as a CNI.

## What to do

1. Modify the config in the `traefik-values.yaml` file.

2. Regenerate the template values.

3. Commit and push the changes.

## Regerenate the template values

```bash
cd argocd/

helm template traefik ./infrastructure/ingress/traefik \
  --values ./infrastructure/ingress/traefik-values.yaml \
  --namespace infrastructure-traefik \
  --create-namespace \
  > infrastructure/ingress/template.yaml
```

## How the template was pulled

```bash
cd argocd/

helm pull traefik/traefik \
    --version 34.2.0 \
    --untar \
    -d infrastructure/ingress/
```

### EOF
