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

**jenkins-patch.yaml**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jenkins
  labels:
    app: jenkins
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jenkins
  template:
    metadata:
      labels:
        app: jenkins
    spec:
      containers:
      - name: jenkins
        image: bitroid/jenkinsnginx:v4
        ports:
        - containerPort: 8080
          name: jenkins-port
        - containerPort: 80
          name: nginx
        volumeMounts:
          - name: jenkins-config
            mountPath: /etc/nginx/conf.d
      volumes:
        - name: jenkins-config
          configMap:
            name: jenkins-config
            items:
              - key: jenkins.config.file
                path: jenkins.conf     
```
**Command to create patch jenkins**
```shell
kubectl apply -f jenkins-patch.yaml
```

**Command to verify new deployment**
```shell
kubectl exec -it deployment.apps/jenkins -- /bin/bash
```

**Command to verify deployment alternative command**
```shell
kubectl exec -it deployment.apps/jenkins -- nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```