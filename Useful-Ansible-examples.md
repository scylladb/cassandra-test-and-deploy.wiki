## Ansible examples
* update one line in cassadra.yaml on all servers

```ansible -i inventories/ec2/ Cassandra -m lineinfile -a "dest='/etc/cassandra/cassandra.yaml' regexp='hinted_handoff_enabled: true' line='hinted_handoff_enabled: false'" -u ubuntu --sudo -v```

You still need to restart the server to apply. Using
```clean_data=true``` on the next stress will do it for you.

* stop (and clean) all Cassandra server which are not seeds
```ansible-playbook -i inventories/ec2/ --limit '!SeedsExIP' stop_server.yaml```
