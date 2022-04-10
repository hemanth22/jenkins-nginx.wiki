kubernetes workaround
=======================


**vi jenkins.configmap.yaml**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: jenkins-config
  namespace: default
data:
  jenkins.config.file: |
    upstream jenkins{
      server 127.0.0.1:8080;
    }

    server {
      listen 80 default_server;
      listen [::]:80 default_server;
      location / {
        proxy_pass http://jenkins;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        }
    }
```
**Create configmap file using below command**

```shell
kubectl create -f jenkins.configmap.yaml
```

**output**
```
configmap/jenkins-config created
```

```shell
kubectl get configmap
```

```shell
kubectl describe configmap/jenkins-config
```

__Output__

```
Name:         jenkins-config
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
jenkins.config.file:
----
upstream jenkins{
  server 127.0.0.1:8080;
}

server {
  listen 80 default_server;
  listen [::]:80 default_server;
  location / {
    proxy_pass http://jenkins;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    }
}

Events:  <none>
```