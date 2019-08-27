# 檢視

檢視 pods 的運作狀況
```
kubectl get pods
```
檢視服務的運作狀況
```
kubectl get svc
```
檢視佈署的狀況
```
kubectl get deployments
```

# 執行服務
我們應該改用 helm 來操作進行佈署
```
kubectl run xxx --image=... --port
```
設定 replica 數量
```
kubectl scale deployments/${service-name} --replicas=3
```
