# Sock Shop on OpenShift 
This repository is for running Sock Shop on Openshift. Original Sock Shop kubernetes manifests need full access to Kubernetes API. Therefore we can't Sock Shop on OpenShift using original those without any modifications. However, manifests in this have been modified to run on OpenShift without cluster-admin privilege.

The manifests work with the default `restricted-v2` SCC on current OpenShift 4.x clusters, without granting `anyuid` or other SCCs:
- Containers listen on unprivileged ports (`8080` for the APIs, `8079` for the front-end). Kubernetes `Service` objects keep exposing port `80` internally, so service-to-service URLs don't change.
- Containers drop all capabilities, disable privilege escalation and use the runtime default seccomp profile.
- Images are compatible with the arbitrary non-root UID assigned by OpenShift.

```
$ oc new-project sock-shop
$ oc apply -f complete-demo.yaml
deployment.apps/carts-db created
service/carts-db created
deployment.apps/carts created
service/carts created
route.route.openshift.io/front-end created
....

$ oc get route
NAME        HOST/PORT                                           PATH      SERVICES    PORT      TERMINATION   WILDCARD
front-end   front-end-sock-shop.apps.xxxxxxxxxxxxxxxxxxxx.com             front-end   web                     None
```

The `front-end` Route is included in `complete-demo.yaml`, so `oc expose service/front-end` is no longer needed.

## How to build catalogue-db and user-db
```
$ docker/user-db-mongodb-container/
$ s2i build . centos/mongodb-34-centos7 mosuke5/sockshop-user-db:latest
```

```
$ docker/catalogue-db-mysql-container/
$ s2i build . centos/mysql-57-centos7 mosuke5/sockshop-catalogue-db:latest
```
