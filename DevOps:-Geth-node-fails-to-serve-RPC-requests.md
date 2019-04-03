When you see following in the `geth` logs:
```
http: Accept error: accept tcp [::]:18555: accept4: too many open files; retrying in 5ms
```

You need to restart the node, then restart all instances of the node-services that are working with that node.