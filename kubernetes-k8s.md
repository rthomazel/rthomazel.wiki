
## K8S

exec command in pod
```sh
kubectl exec --stdin --tty $POD -c $CONTAINER -- /bin/sh
kubectl run --rm -i --tty redisbox --image=[gcr.io/google_containers/redis:v1](http://gcr.io/google_containers/redis:v1) -- sh
```

psql
```sh
PGPASSWORD=$(gcloud auth print-access-token) psql -U thom.ribeiro@eleanorhealth.com -d hub -h /home/vacation/.eleanor_sql_sockets/ele-qa-436057:us-east1:eleanor-postgres
```

get secrets
```sh
kubectl get secrets -o jsonpath='{.data.FOO_DATA}' $CONTAINER
```

```sh
kubectl edit secrets
kubectl get pods
kubectl describe pod
kubectl logs --tail=100 $POD $CONTAINER
```

k8s scheduling/cron scheduling syntax helper comment
```sh
# ┌───────────── minute (0 - 59)
# │ ┌───────────── hour (0 - 23)
# │ │ ┌───────────── day of the month (1 - 31)
# │ │ │ ┌───────────── month (1 - 12)
# │ │ │ │ ┌───────────── day of the week (0 - 6) (Sunday to Saturday;
# │ │ │ │ │                                   7 is also Sunday on some systems)
# │ │ │ │ │
# │ │ │ │ │
# * * * * *
```

k8s jobs and crons

```sh
# job from cron
kubectl create job --from=cronjob/hub-server-sync-athena-ticklers my-job
```

## pod details

kubectl get pod hub-server-insurance-cleanup-4wb86-9nw44 --output=yaml

## kubeconform

syntax checking and schema

```bash
kubeconform --strict --schema-location=https://raw.githubusercontent.com/yannh/kubernetes-json-schema/master --schema-location=https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json <folder with k8s ymls>
```

## current context

```bash
kubectl config current-context
```

## restart app

```bash
kubectl rollout restart deployment <deployment-name>
```
zero downtime if rolling

## deploy shorthand

The deploy/feature-flag shorthand is a kubectl feature that lets you target a resource type directly instead of a pod name.
kubectl resolves it for you — it looks up the Deployment, finds a running pod that belongs to it, and execs into that pod.
Same works for other resource types:

```bash
kubectl exec -it deploy/feature-flag -- ...
kubectl exec -it statefulset/my-db -- ...
kubectl exec -it daemonset/my-agent -- ...
```

It's particularly useful for Deployments because pod names are unstable. With a single-replica Deployment like feature-flag (and Recreate strategy), there's always exactly one pod, so the resolution is unambiguous. With multiple replicas it picks one arbitrarily, which is fine for most debugging purposes.