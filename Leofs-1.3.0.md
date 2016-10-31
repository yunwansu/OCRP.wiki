## LeoFS Install & Configuration

### LeoFS
```bash
Current Version : 1.3.0
{leofs_install_path} : /opt/leofs (symbolic link to /usr/local/leofs)

gateway, manager-master/slave : 192.168.1.174
storages : 192.168.1.171 ~ 192.168.1.173
```

### Prerequisite

```bash
## set install path to /bigData

sudo mkdir /opt/leofs
sudo ln -s /opt/leofs /usr/local/leofs
```

### Install
```bash
## Download the debian package.
wget https://github.com/leo-project/leofs/releases/download/1.3.0/leofs_1.3.0-1_ubuntu-16.04_amd64.deb

## Install the package by dpkg
sudo dpkg -i leofs_1.3.0-1_ubuntu-16.04_amd64.deb
```

### Configuration - Manager-Master Node
```bash
## go to installed path (here, manager_0)
cd /usr/local/leofs/1.3.0/manager_0

## edit configuration file
sudo vi etc/leo_manager.conf

(set these values)
manager.partner = manager_1@{slave_manager_node_ip}

system.dc_id = {your_data_centre_id} ## e.g. cubem_dc_1

system.cluster_id = {your_cluster_id} ## e.g. cubem_leofs_1

consistency.num_of_replicas = 3

consistency.write = 1
consistency.read = 1
consistency.delete = 1

consistency.rack_aware_replicas = 0

mnesia.dir = ./work/mnesia/{master_manager_node_ip}

nodename = manager_0@{master_manager_node_ip}

```

### Configuration - Manager-Slave Node
```bash
## go to installed path (here, manager_1)
cd /usr/local/leofs/1.3.0/manager_1

## edit configuration file
sudo vi etc/leo_manager.conf

(set these values)
manager.partner = manager_0@{master_manager_node_ip}


mnesia.dir = ./work/mnesia/{slave_manager_node_ip}

nodename = manager_1@{slave_manager_node_ip}

```
### Configuration - Gateway Node
```bash
## go to installed path
cd /usr/local/leofs/1.3.0/leo_gateway

## edit configuration file
sudo vi etc/leo_gateway.conf

(set these values)
managers = [manager_0@{master_manager_node_ip},manager_1@{slave_manager_node_ip}]

protocol = s3

http.port = {port_for_HTTP_connections} ## e.g. 38080

nodename = gateway_0@{your_gateway_ip}

```

### Configuration - Storage Node
```bash
## go to installed path (here, leo_storage)
cd /usr/local/leofs/1.3.0/leo_storage

## edit configuration files
sudo vi etc/leo_storage.conf

(set these values)
managers= [manager_0@{master_manager_node_ip}, manager_1@{slave_manager_node_ip}]

nodename = storage@{storage_node_ip}

erlang.secio = true


## edit storage schema configuration file
sudo vi etc/leo_storage.schema
## uncomment rows
{mapping,
 "erlang.secio",
 "vm_args.+secio",
 [
  {default, false}
 ]}.
```

## Start Cluster
```bash
## 1. Manager-Master Node(s)

sudo /usr/local/leofs/1.3.0/leo_manager_0/bin/leo_manager start

## 2. Manager-Slave Node(s)

sudo /usr/local/leofs/1.3.0/leo_manager_1/bin/leo_manager start

## 3. Storage Node(s)

sudo /usr/local/leofs/1.3.0/leo_storage/bin/leo_storage start

## 4. Gateway(s)

sudo /usr/local/leofs/1.3.0/leo_gateway/bin/leo_gateway start

## 5. Start Cluster
## If your first starting leofs cluster,
## In the manager-master node,
sudo /usr/local/leofs/1.3.0/leofs-adm start

```

## Add New Storage Node
```bash
## after install and configuration, run node
## In the manager-master node,

## Check status
/usr/local/leofs/1.3.0/leofs-adm status

## If your new node come up,
/usr/local/leofs/1.3.0/leofs-adm rebalance
```

## Use of LeoFS
```bash
## In the manager-master node,

## create user
/usr/local/leofs/1.3.0/leofs-adm create-user {user_name}
## this command print access-key-id and secret-access-key
access-key-id: <access-key-id>
secret-access-key: <secret-access-key>
## You will be memorize these values for leofs

## create bucket
/usr/local/leofs/1.3.0/leofs-adm add-bucket {bucket_name} <access-key-id>

```