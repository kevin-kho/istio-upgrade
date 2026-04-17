Purpose of this repo is to template out Istio Resources that we can upgrade by just bumping versions. See if it works.

1. Generate istio base, cni, gateway, istiod
2. Install in specific order:
   - base
   - istiod
   - cni
   - gateway
3. Have ArgoCD take ownership of said resources
