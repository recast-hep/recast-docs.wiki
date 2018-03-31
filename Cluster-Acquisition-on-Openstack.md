```
openstack coe cluster create --cluster-template kubernetes-preview --flavor m2.large --master-flavor m2.large --keypair openstack --node-count 15 staging15

openstack coe cluster config > setup.sh

```