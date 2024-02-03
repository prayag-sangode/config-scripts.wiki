```bash
root@k8s-node1:~# ls
read-rbac.sh  snap  write-rbac.sh
root@k8s-node1:~# bash read-rbac.sh
Enter the namespace: dev
Enter the username: john
serviceaccount/john created
clusterrole.rbac.authorization.k8s.io/john-read-only created
rolebinding.rbac.authorization.k8s.io/john-read-only created
john's kubeconfig with read-only access was created into /root/kubeconfig-dev-john-read-only-2024-02-03-152012
If you want to test execute this command `KUBECONFIG=/root/kubeconfig-dev-john-read-only-2024-02-03-152012 kubectl get po`
root@k8s-node1:~# KUBECONFIG=/root/kubeconfig-dev-john-read-only-2024-02-03-152012 kubectl get po
NAME                          READY   STATUS    RESTARTS      AGE
my-app-75566cfc8b-lf625       1/1     Running   1 (24m ago)   5h22m
my-deploy2-6495b478d6-f96nh   1/1     Running   1 (24m ago)   5h22m
root@k8s-node1:~# kubectl get all
NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   7h48m
root@k8s-node1:~# KUBECONFIG=/root/kubeconfig-dev-user-read-only-2024-02-03-090742 kubectl create deployment my-deploy2 --image=httpd -n dev
W0203 15:20:39.744801   15282 loader.go:221] Config not found: /root/kubeconfig-dev-user-read-only-2024-02-03-090742
error: failed to create deployment: Post "http://localhost:8080/apis/apps/v1/namespaces/dev/deployments?fieldManager=kubectl-create": dial tcp 127.0.0.1:8080: connect: connection refused
root@k8s-node1:~# bash write-rbac.sh
Enter the namespace: dev
Enter the username: sarah
Enter the cluster_name:
serviceaccount/sarah created
clusterrole.rbac.authorization.k8s.io/sarah-read-write created
rolebinding.rbac.authorization.k8s.io/sarah-read-write created
sarah's kubeconfig with read-write access was created into /root/kubeconfig-dev-sarah-read-write-2024-02-03-152116
If you want to test execute this command `KUBECONFIG=/root/kubeconfig-dev-sarah-read-write-2024-02-03-152116 kubectl get po`
root@k8s-node1:~# KUBECONFIG=/root/kubeconfig-dev-sarah-read-write-2024-02-03-152116 kubectl get po
NAME                          READY   STATUS    RESTARTS      AGE
my-app-75566cfc8b-lf625       1/1     Running   1 (25m ago)   5h23m
my-deploy2-6495b478d6-f96nh   1/1     Running   1 (25m ago)   5h23m
root@k8s-node1:~# KUBECONFIG=/root/kubeconfig-dev-user-read-only-2024-02-03-090742 kubectl create deployment my-deploy2 --image=httpd -n dev
W0203 15:21:33.106310   15848 loader.go:221] Config not found: /root/kubeconfig-dev-user-read-only-2024-02-03-090742
error: failed to create deployment: Post "http://localhost:8080/apis/apps/v1/namespaces/dev/deployments?fieldManager=kubectl-create": dial tcp 127.0.0.1:8080: connect: connection refused
root@k8s-node1:~# KUBECONFIG=/root/kubeconfig-dev-sarah-read-write-2024-02-03-152116 kubectl create deployment my-deploy2 --image=httpd -n dev
error: failed to create deployment: deployments.apps "my-deploy2" already exists
root@k8s-node1:~# KUBECONFIG=/root/kubeconfig-dev-sarah-read-write-2024-02-03-152116 kubectl create deployment my-deploy3 --image=httpd -n dev
deployment.apps/my-deploy3 created
root@k8s-node1:~#
