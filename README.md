# Argo CD GitOps Repository for Kubernetes Cluster

This repository implements GitOps practices for managing Kubernetes clusters using Argo CD.
It is only related to the services that I host in my homelab.

### Why ArgoCD

I already worked on a Flux2 based cluster in the past, and
wanted to try something new.

And of course, Jenkins sucks, because it is written in Java, 
and because it is based on a "Push model".

## Installing ArgoCD for the first time

Just following 
[***the DOC***](https://argo-cd.readthedocs.io/en/stable/getting_started/).

1. Ensure first to retrieve the `kubeconfig` file from terraform.

2. Install ArgoCD in the cluster.

```bash
kubectl create namespace argocd

kubectl apply -n argocd --server-side --force-conflicts \
    -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

3. Access the WebUI.

My setup in my homelab is made of VLans and some firewall rules
are just blocking any clever port forwarding.

That's why I prefer using a LoadBalancer service here, 
in order to get a static IP address and port.
So it requires a well configured load balancing, see the 
[https://gitea.server.local.c4pt41nr3x.xyz/gitops/terraform](https://gitea.server.local.c4pt41nr3x.xyz/gitops/terraform)
repository for that.

```bash
kubectl patch svc argocd-server -n argocd \
    -p '{"spec": {"type": "LoadBalancer"}}'

# Wait like 10seconds.
kubectl get svc argocd-server -n argocd \
    -o=jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

4. Get the admin default password (optional, a true hacker never uses webUI 
(this time im joking btw)).

You will need the 
[***argocd cli tool***](https://argo-cd.readthedocs.io/en/stable/cli_installation/),
and a defined `kubeconfig` file.

```bash
argocd admin initial-password -n argocd
```

5. Apply the argocd bootstrap manifest file.

```bash
cd argocd/
kubectl apply -k bootstrap/

# In fact, you actually just need to apply the `application.yaml` file,
# but there are more words to type, just basic laziness XD.
kubectl apply -f bootstrap/application.yaml
```

After that, any modification in this repo will be pulled by the ArgoCD agent.

After those steps, everything will be finally managed "as code" by using
some 
[***Kustomize***](https://kustomize.io/)
and
[***Helm***](https://helm.sh/docs/topics/charts/)
configuration files defined right here in this same repo.

## Verify the files

Imagine if something would be able to test if a kubernetes yaml file 
is correct or not.
It exists, and is called https://hub.datree.io/

1. Install the CLI tool:

```bash
podman pull docker.io/datree/datree
```

2. Use the CLI tool:

```bash
podman run --rm -v .:/workspace --workdir /workspace -it datree test
```

## Sources

- https://www.jonashietala.se/blog/2026/07/23/gitops_with_argocd/
- https://www.youtube.com/watch?v=MeU5_k9ssrs
- https://www.youtube.com/watch?v=a7dw_LffcbE
- https://www.youtube.com/watch?v=Yb3_4PZX0B0
- https://octopus.com/blog/how-to-structure-your-argo-cd-repositories-using-application-sets
- https://emissary-ingress.dev/docs/1.14/howtos/auth-kubectl-keycloak/
- And the doc of course

### EOF
