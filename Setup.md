# Setup

## Requirements

1. Kubernetes
2. Helm 

## Download

Download scalarm from Scalarm/charts repo

## Installation

1. Init helm server using cmd: 
```
helm init
```
2. When tiller pod is ready use cmd:
```
#download dependencies - mongodb and redis
helm dep up scalarm
#run scalarm with its dependencies
helm install scalarm
```

## Using

### NodePort

#### Get node ip and node port:
```
#get ip from label "Node"
kubectl describe pod <scalarm-pod-name>
#get node port
kubectl describe svc <scalarm-service-name> 
```
#### Open scalarm login page:
```
https://NODEIP:NODEPORT
```

#### Create user
```
#exec container in bash
kubectl exec -it <scalarm-pod-name> bash
#open rails console and create user: login=scalarm password=scalarm
rails c
#then
u = ScalarmUser.new(login: 'scalarm')
u.password = 'scalarm'
u.save
exit
```
Now sign in using basic auth 

## Changes

You can change env variables and values of dependencies in values.yaml. 

### Optional
Disable persistence in mongodb and redis:
```
mongodb:
  persistence:
    enabled: false

redis:
  persistence: 
    enabled: false
```

Enable redis usePassword option:
```
redis:
  usePassword: true
```