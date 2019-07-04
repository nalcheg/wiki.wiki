[Setup official doc](https://kubernetes.io/docs/setup/) \
[[Helm]]
<details><summary>setup with kubespray</summary>
<a href="https://github.com/kubernetes-incubator/kubespray">https://github.com/kubernetes-incubator/kubespray</a><br/>
inventory/inventory.cfg<br/>
<pre>
kubemaster ansible_ssh_host=192.168.0.90  #ip=10.3.0.3
kubnode1 ansible_ssh_host=192.168.0.91    #ip=10.3.0.4
kubnode2 ansible_ssh_host=192.168.0.92    #ip=10.3.0.5<br/>
[kube-master]
kubemaster<br/>
[etcd]
kubemaster
kubnode1
kubnode2<br/>
[kube-node]
kubnode1
kubnode2<br/>
[k8s-cluster:children]
kube-node
kube-master
</pre>
roles/kubernetes/preinstall/tasks/verify-settings.yml
<pre>поменять необходимые лимиты памяти (искать memory)</pre>
inventory/group_vars/k8s-cluster.yml
<pre>
kube_network_plugin: выбрать из calico, contiv, weave or flannel
</pre>
<pre>ansible-playbook -u root -i inventory/inventory.cfg cluster.yml</pre>
</details>

<details><summary>авторизация дэшборда kubectl create -f dashboard-admin.yaml</summary><pre>
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: kubernetes-dashboard
  labels:
    k8s-app: kubernetes-dashboard
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: kubernetes-dashboard
  namespace: kube-system
</pre></details>

<details><summary>что бы показывало графики CPU и памяти</summary><pre>
kubectl create -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/grafana.yaml
kubectl create -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/influxdb/heapster.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/rbac/heapster-rbac.yaml<br/>
kubectl get pod kubernetes-dashboard-417166742-nbglz -n kube-system -o yaml | kubectl replace --force -f -
</pre></details>

<details><summary>"disable" RBAC for Helm</summary><pre>
kubectl create clusterrolebinding permissive-binding --clusterrole=cluster-admin --user=admin --user=kubelet --group=system:serviceaccounts;
</pre></details>

<details><summary>NFS Persistent Volume example</summary><pre>
apiVersion: v1
kind: PersistentVolume
metadata:
 name: datavol
 labels:
   volume: my-volume
spec:
  accessModes:
    - ReadWriteOnce
  capacity:
    storage: 50Gi
  nfs:
    server: 10.233.118.64
    path: "/mnt/data"
</pre></details>
