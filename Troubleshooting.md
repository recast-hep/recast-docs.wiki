Restart all kubelets


```
<grep too all nodes> |while read node;do
  ssh -n -i ~/openstack/openstack.pem -o ConnectTimeout=30 -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no 
  fedora@$node "sudo systemctl restart kubelet";
done
```