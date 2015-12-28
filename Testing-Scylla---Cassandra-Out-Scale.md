The following is a recipe for testing Scylla / Cassandra scale from a cluster of 2 nodes to a cluster of 10 nodes, while measuring throughput with cassandra-stress

Switch Cassandra with Scylla on all commands below to test Scylla.


1.  Launching a 2 node cluster
  ```
  ./ec2-setup-cassandra.sh -e "cluster_nodes=2" -e "instance_type=m3.large"
  ```
1. Launching 2 loaders
  ```
  ./ec2-setup-loadgen.sh -e "load_nodes=2" -e "instance_type=c3.8xlarge" -e "install=false"
  ```
1. Short warm up run
  ```
  ./ec2-stress.sh 1 -e "load_name=init.v1" -e "stress_options='-errors ignore'" -e "command_options=duration=3m" -e "threads=750" -e "clean_data=true" -e "server=cassandra"
  ```
1. Adding stopped nodes to the cluster
  ```
  ./ec2-add-node-to-cluster.sh  -e "server=Cassandra" -e "cluster_nodes=8" -e "stopped=true" -e "instance_type=m3.large" -e   "install=false"
  ```
1. Running a long stress test (45 min)
  ```
  ./ec2-stress.sh 1 -e "load_name=scale_from_2_to_10.m3.large.v1" -e "stress_options='-errors ignore'" -e   "command_options=duration=45m" -e "threads=750" -e "clean_data=true" -e "server=cassandra" -v 2>&1 | tee stress.log & sleep 600 ; 
  ```
1. Starting the stopped servers one by one
  ```
  ./ec2-start-server.sh 8
  ```
