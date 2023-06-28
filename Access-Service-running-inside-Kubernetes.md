Assuming that the service named "foo" has a clusterip port 80 (clusterip is the default type)

## kubectl port-forward
```
kubectl port-forward services/foo :80
```

Output will be like
```
Forwarding from 127.0.0.1:39037 -> 9090
Handling connection for 39027
```

Depending on where kubernetes is running it may be necessary to set up an ssh tunnel also