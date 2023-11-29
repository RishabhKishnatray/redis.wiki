Before performing Redis Data Replication you should ensure that Redis master-slave is correctly configured.
Run the below command on both the master and slave servers to check their status:
```
redis-cli ping
```
You should receive a "PONG" response from both servers, indicating that they are running.

## Check Replication Status
You can check the replication status by using the following command on the slave server:
```
redis-cli info replication
```
Look for the role field in the output. It should be "slave," and the master_host and master_port fields should contain the correct information about the master.

## Write Data to the Master Node
Use a Redis command-line interface to connect to the Redis master node.

Example command for writing data:
```
redis-cli -h master_ip -p master_port
SET key value
```

## Read Data from the Slave Node
Connect to the Redis slave node using a Redis command-line interface.

Example command for reading data:
```
redis-cli -h slave_ip -p slave_port
GET key
```

Confirm that the data read from the slave node matches the data written to the master. The value retrieved from the slave should be the same as the one written to the master.