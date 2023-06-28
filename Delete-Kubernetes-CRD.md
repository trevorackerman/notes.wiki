Get rid of the finalizers

```
$ kubectl patch some.crd/crd_name -p '{"metadata":{"finalizers":[]}}' --type=merge
$ kubectl delete crd some.crd/crd_name
```
