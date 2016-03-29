## Ansible examples
* update one line in cassadra.yaml on all servers

```ansible -i inventories/ec2/ Cassandra -m lineinfile -a "dest='/etc/cassandra/cassandra.yaml' regexp='hinted_handoff_enabled: true' line='hinted_handoff_enabled: false'" -u ubuntu --sudo -v```

You still need to restart the server to apply. Using
```clean_data=true``` on the next stress will do it for you.

* stop (and clean) all Cassandra server which are not seeds
```ansible-playbook -i inventories/ec2/ --limit '!SeedsExIP' stop_server.yaml```

* Update the snitch in all Scylla servers
```ansible -i inventories/ec2/ Scylla --limit "tag_user_`echo $ANSIBLE_EC2_PREFIX`" -m lineinfile -a "dest='/etc/scylla/scylla.yaml' regexp='endpoint_snitch: SimpleSnitch' line='endpoint_snitch: Ec2Snitch'" -u centos --sudo```

* stop scylla servers
```
ansible-playbook -i inventories/ec2/ --limit "Scylla:&tag_user_`echo $ANSIBLE_EC2_PREFIX`" stop_server.yaml -vvv
```

* start all stopped scylla servers
```
./ec2-start-server.sh
```