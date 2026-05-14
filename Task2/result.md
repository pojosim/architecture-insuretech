## Статистика работа Horizontal Pod Auto Scaling

```commandline
λ kubectl get hpa -w
NAME               REFERENCE                 TARGETS                 MINPODS   MAXPODS   REPLICAS   AGE
scaletestapp-hpa   Deployment/scaletestapp   memory: 16%/80%         1         10        1          60s
scaletestapp-hpa   Deployment/scaletestapp   memory: 32%/80%         1         10        1          3m
scaletestapp-hpa   Deployment/scaletestapp   memory: 63%/80%         1         10        1          4m
scaletestapp-hpa   Deployment/scaletestapp   memory: 82%/80%         1         10        1          5m
scaletestapp-hpa   Deployment/scaletestapp   memory: 91%/80%         1         10        1          6m
scaletestapp-hpa   Deployment/scaletestapp   memory: 91%/80%         1         10        2          6m15s
scaletestapp-hpa   Deployment/scaletestapp   memory: 56%/80%         1         10        2          7m
scaletestapp-hpa   Deployment/scaletestapp   memory: 54%/80%         1         10        2          8m
scaletestapp-hpa   Deployment/scaletestapp   memory: 54%/80%         1         10        2          9m
scaletestapp-hpa   Deployment/scaletestapp   memory: 56%/80%         1         10        2          10m
scaletestapp-hpa   Deployment/scaletestapp   memory: 57%/80%         1         10        2          11m
scaletestapp-hpa   Deployment/scaletestapp   memory: 56%/80%         1         10        2          12m
scaletestapp-hpa   Deployment/scaletestapp   memory: 63%/80%         1         10        2          13m
scaletestapp-hpa   Deployment/scaletestapp   memory: 69%/80%         1         10        2          14m
scaletestapp-hpa   Deployment/scaletestapp   memory: 77%/80%         1         10        2          15m
scaletestapp-hpa   Deployment/scaletestapp   memory: 80%/80%         1         10        2          16m
scaletestapp-hpa   Deployment/scaletestapp   memory: 80%/80%         1         10        2          17m
scaletestapp-hpa   Deployment/scaletestapp   memory: 82%/80%         1         10        2          18m
scaletestapp-hpa   Deployment/scaletestapp   memory: 81%/80%         1         10        2          19m
scaletestapp-hpa   Deployment/scaletestapp   memory: 83%/80%         1         10        2          20m
scaletestapp-hpa   Deployment/scaletestapp   memory: 83%/80%         1         10        2          21m
scaletestapp-hpa   Deployment/scaletestapp   memory: 83%/80%         1         10        2          22m
scaletestapp-hpa   Deployment/scaletestapp   memory: 88%/80%         1         10        2          23m
scaletestapp-hpa   Deployment/scaletestapp   memory: 94%/80%         1         10        2          24m
scaletestapp-hpa   Deployment/scaletestapp   memory: 94%/80%         1         10        3          24m
scaletestapp-hpa   Deployment/scaletestapp   memory: 69%/80%         1         10        3          25m
scaletestapp-hpa   Deployment/scaletestapp   memory: 70%/80%         1         10        3          26m
```

![k8s-shoot.jpg](screenshots/k8s-shoot.jpg)
