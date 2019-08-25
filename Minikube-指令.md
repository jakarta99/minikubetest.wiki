# minikube 基本指令
啟動 minikube
```
minikube start
```
關閉 minikube
```
minikube stop
```
刪除 minikube 
```
minikube delete
```
查看版本號
```
minikube version
```
# 檢視 dashboard
```
minikube dashboard
```
# 檢視網路服務狀態
通常我們會先用 kubectl 檢視服務註冊的情況, 再去查看 kubernetes 對外服務的網址
```
kubectl get svc 
```
```
minikube service ${service-name}
```

