The following bring the system to a state repair is needed, and will do substantial work

1. Create 3 node cluster and 1 loader on EC2

  ```
  ./ec2-setup-loadgen.sh -e "load_nodes=1"
  ./ec2-setup-cassandra.sh -e "cluster_nodes=3"
  ```

1. Set hinted handoff to false on all servers
  ```
  ansible -i inventories/ec2/ Cassandra -m lineinfile -a "dest='/etc/cassandra/cassandra.yaml' regexp='hinted_handoff_enabled: true' line='hinted_handoff_enabled: false'" -u ubuntu --sudo -v
```

1. Clean and restart cluster
  ```
  ansible-playbook -i inventories/ec2/ --limit "tag_user_`echo $ANSIBLE_EC2_PREFIX`" clean_data.yaml -e "clean_data=true"
  ```
1. Put one server down
  ```
  ./ec2-stop-server.sh 52.25.106.93
  ```
(use external ip of one of the servers)

1. Insert 1M rows
  ```
  ./ec2-stress.sh 1 -e "load_name=load_data1.rf2" -e "stress_options='-schema \"replication(factor=2)\"'" -e "command_options=n=1000000" -e "clean_data=false" -e "server=cassandra"
  ```

1. Take the server up again
  ```
  ./ec2-start-server.sh
  ```  
  (no parameter)

1. ssh to one of the cluster server abd run ```nodetool repair``` 