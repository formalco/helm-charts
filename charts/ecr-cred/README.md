# ECR credentials

`ecr-cred` creates and periodically refreshes the `formal-ecr-secret` image pull
secret so Kubernetes clusters outside AWS can pull Formal images from Amazon ECR.

## Upgrading from 0.4.x or earlier

Starting in `0.5.0`, the AWS credentials `Secret`, `ServiceAccount`, `Role`, and
`RoleBinding` are managed as normal Helm release resources instead of `pre-install`
hooks so `helm uninstall` removes them cleanly. Because `0.4.x` and earlier created
those objects outside release tracking (and `helm uninstall` on those versions
leaves them behind), upgrading requires one of the following:

- **Helm 3.17+ (recommended):** pass `--take-ownership` to adopt the existing
  objects in place:

  ```sh
  helm upgrade formal-ecr-cred formal/ecr-cred \
    --namespace formal \
    --values ecr-cred-values.yaml \
    --take-ownership
  ```

- **Helm < 3.17:** delete the leftover hook resources before upgrading:

  ```sh
  kubectl delete serviceaccount,role,rolebinding formal-ecr-secret-manager --namespace formal
  # Only if the chart manages your AWS credentials secret (skip if managed externally, e.g. External Secrets):
  kubectl delete secret formal-connector-ecr --namespace formal
  helm upgrade formal-ecr-cred formal/ecr-cred \
    --namespace formal \
    --values ecr-cred-values.yaml
  ```

  If you set `fullnameOverride`, replace `formal-connector-ecr` with `formal-<fullnameOverride>-ecr`.
