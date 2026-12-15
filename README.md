# Monica on Argo CD

This package translates the [Monica Docker Compose install](https://my.monicahq.com/docs/en/run-your-own-instance/install#install-with-docker-compose) to Kubernetes. Apache, the queue worker, and the scheduler share one Pod and the same persistent application storage. MySQL 8.4 runs separately with its own persistent volume. This is a single-instance deployment, not a high-availability setup.

## Configure and deploy

1. In [`monica/kustomization.yaml`](monica/kustomization.yaml), set `APP_URL` to the HTTPS URL users will open and set `APP_TRUSTED_PROXIES` to the addresses or CIDRs of your external reverse proxy as seen by Monica. Do not use `*` if other clients can reach the app directly.
2. This deployment assumes `amd64` worker nodes because the pinned Monica image is published for `linux/amd64`. On a mixed-architecture cluster, constrain the Monica Deployment to `amd64` nodes. A default StorageClass that supports `ReadWriteOnce` is also required. To use a non-default class or adjust capacity, edit [`monica/storage.yaml`](monica/storage.yaml) before the first sync.
3. Create the namespace and generate the runtime Secret once, on the destination cluster. If you already have an instance or are restoring one, provision the original key and the matching database credentials instead. Never commit these values to Git.

   ```sh
   kubectl create namespace monica
   (
     set -eu
     app_key="$(openssl rand -base64 32)"
     db_password="$(openssl rand -hex 32)"
     printf 'APP_KEY=base64:%s\nDB_PASSWORD=%s\n' "$app_key" "$db_password" |
       kubectl -n monica create secret generic monica-secret --from-env-file=/dev/stdin
   )
   ```

4. Set `spec.source.repoURL` and `targetRevision` in [`argocd/monica.yaml`](argocd/monica.yaml) to point at your Git repository and branch, then push the files.

   If the repository is private, give Argo CD read access. Create a [fine-grained personal access token](https://github.com/settings/personal-access-tokens/new) whose resource owner is the repository owner, limited to this one repository, with **Contents: Read-only**. Then register it on the cluster running Argo CD. The token is read from a hidden prompt, so it stays out of your shell history and out of Git:

   ```sh
   (
     set -eu
     printf 'GitHub token: '; read -rs token; echo
     printf '%s' "$token" | kubectl -n argocd create secret generic repo-argo-deployments \
       --from-literal=type=git \
       --from-literal=url=https://github.com/ibaileysoftware/argo-deployments.git \
       --from-literal=username=git \
       --from-file=password=/dev/stdin
     kubectl -n argocd label secret repo-argo-deployments argocd.argoproj.io/secret-type=repository
   )
   ```

   The `url` must match `repoURL` exactly. When the token expires, replace the `password` value in the Secret.

   Apply the Application:

   ```sh
   kubectl apply -f argocd/monica.yaml
   ```

5. Sync `monica` in Argo CD. Sync is manual by default. If you deployed the earlier Ingress, enable pruning for this sync to remove it. Get the NodePort Kubernetes assigned to the web Service:

   ```sh
   kubectl -n monica get service monica -o jsonpath='{.spec.ports[0].nodePort}{"\n"}'
   ```

   The NodePort serves plain HTTP. Monica generates HTTPS links in production, so point an external HTTPS reverse proxy at `http://<node-ip>:<node-port>`, have it forward the original host and HTTPS scheme, and restrict access to the NodePort to the proxy. Open the HTTPS URL you set in `APP_URL`.

   To inspect startup on the destination cluster:

   ```sh
   kubectl -n monica rollout status deployment/monica --timeout=10m
   kubectl -n monica logs deployment/monica -c web --tail=100
   ```

## Upgrades and backups

- Back up the MySQL data and Monica's storage volume, and keep a separate secure copy of `APP_KEY`. Argo CD will not prune or delete the claims, but deleting the namespace or the claims directly can still destroy data.
- Dependabot checks every directory weekly for container image updates in Kubernetes `image:` fields. Keep each image as a full `image: registry/name:tag@sha256:digest` value in the manifest; Dependabot does not read Kustomize `images` overrides. Monica follows digest changes for `main-apache`; MySQL stays on the 8.4 release line. Dependabot only opens pull requests. Sync is manual, so back up before syncing a merged update.
- The upstream image applies database migrations on web startup; the queue and scheduler wait for web startup to finish. Expect brief downtime when the single app Pod is replaced.
- Changing `DB_PASSWORD` in the Secret does not change the password of an existing MySQL user. Coordinate password rotation in MySQL with the Secret update and workload restarts. Do not regenerate `APP_KEY` for a running instance; follow the [upstream key rotation guidance](https://my.monicahq.com/docs/en/run-your-own-instance/configuration-reference#the-encryption-key).
