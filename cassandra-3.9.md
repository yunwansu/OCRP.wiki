## 1.카산드라 설치 ##
다음을 터미널 창에 입력하여 저장소를 등록한다.(3.9버전 기준)

```
echo "deb http://www.apache.org/dist/cassandra/debian 39x main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list
sudo apt-get update
```
만약 다음과 같은 에러를 만나면

```
GPG error: http://www.apache.org 39x InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 749D6EEC0353B12C(공개키)

```
(*공캐키는 예제와 다르기 때문에 출력된 에러 마지막 부분의 공개키를 복사해서 사용한다.)

다음과 같이 공개키 749D6EEC0353B12C를 등록해 준다.

```
gpg --keyserver pgp.mit.edu --recv-keys 749D6EEC0353B12C
gpg --export --armor 749D6EEC0353B12C | sudo apt-key add -
```
공개키를 등록했다면 다시 한번 저장소 업데이트를 해준다.

```
sudo apt-get update
sudo apt-get install cassandra
```
설치에 성공했다면 sudo service cassandra start 또는 stop으로 카산드라를 시작하거나 종료시킬 수 있지만 일반적으로 자동으로 서비스가 시작된다.

## 2.CQL(Cassandra Query Language) ##

CQL은 SQL과 같은 모델을 제공해 주기 때문에 SQL명령을 사용이 가능하다.
그 이외의 다른 부분은 카산드라는 database대신 keyspace라는 용어를 사용한다.
sql과 같이 create keyspace 할 수 있고 keyspace를 생성할 때 옵션을 줄 수 있다.

replication 	The replication strategy and options to use for the keyspace (see details below)     
 durable_writes  keyspace를 업데이트 할 때 커밋로그를 사용할 지

## 3.multi-node cluster만들기 ##
 
한대의 서버에 설치된 카산드라를 single-node cluster(싱글 노드 클러스터)이라고 한다. 그리고 싱글 노드들을 묶어 다중 노드 클러스터로 묶어준다.

 **3.1)서비스 종료**

카산드라가 켜져있다면 카산드라를 stop시킨다.
   
다음 명령을 통해 서비스가 켜져있는지 확인 할 수 있다.

```   
sudo service cassandra status
```

카산드라가 종료되면 기본 데이터셋을 제거한다.

```
sudo rm -rf /var/lib/cassandra/data/system/*
```

 **3.2)카산드라 설정**

    카산드라 설정은 /etc/cassandra/  위치에 cassandra.yaml 파일로 존재한다.
    멀티노드로 묶기 위해 필요한 설정들을 살펴보자면

     cluster_name : 카산드라 클러스터의 이름, 하나의 클러스터에 참가하기 위해서는 모두 같은 이름이어야 한다.
     -seeds : 클러스터의 시드 노드를 설정
     listen_address : 클러스터의 노드들이 해당 노드에 접속하기 위한 ip주소
     rpc_address : 원격프로시져호출을 하기 위한 ip주소
     endpoint_snitch : 노드가 전체 네트워크 토플로지에서 그룹화 되는 방법을 정의 하는 역할
     auto_bootstrap : 자신이 부족한 데이터를 주변의 노드들로부터 가져오는 동기화 설정이다. 이 설정은 카산드라 설정에는 없는 설정이다. seed node는 설정 마지막에 false로 설정하여 추가하면 된다.

 **3.3)방화벽 설정**

   방화벽에 다음 포트를 열어준다.
   
7000 : command 그리고 data를 위한 포트
   
 9242 : cqlsh에서 사용하는 기본포트로 클러스터를 연결하기 위해 열어줌
  
```
sudo ufw allow 7000/tcp
sudo ufw allow 9042/tcp
```

**3.4)클러스터 상태 확인하기**

다음 명령을 이용하여 클러스터의 상태를 확인할 수 있다.

```
sudo nodetool status

Datacenter: datacenter1
=======================
Status=Up/Down
|/ State=Normal/Leaving/Joining/Moving
--  Address      Load       Tokens       Owns    Host ID                               Rack
UN  192.168.1.4  147.48 KB  256          ?       f50799ee-8589-4eb8-a0c8-241cd254e424  rack1
UN  192.168.1.6  139.04 KB  256          ?       54b16af1-ad0a-4288-b34e-cacab39caeec  rack1

Note: Non-system keyspaces don't have the same replication settings, effective ownership information is meaningless
```

