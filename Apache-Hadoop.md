## Installing Hadoop multi-node cluster
### Preparation
1. Create instance on GCP
   - e2-small(vCPU 2,2GB Memory)
   - boot disk = ubuntu 22.04LTS

2. install JDK
```sh
sudo apt-get update
sudo apt-get install openjdk-11-jdk # hadoop 3.4는 java 11 까지 지원

which javac # /usr/bin/javac 로 나올 것임
readlink -f /usr/bin/javac # 심볼릭 링크 설정 확인

ubuntu@<host>:~$ readlink -f /usr/bin/javac
/usr/lib/jvm/java-11-openjdk-amd64/bin/javac
```

3. Download and install Hadoop 
- [Apache Hadoop downloaad](https://hadoop.apache.org/releases.html#Download)
```sh
sudo apt-get update & apt-get install wget
sudo wget https://dlcdn.apache.org/hadoop/common/hadoop-3.3.4/hadoop-3.3.4.tar.gz
sudo tar xvzf hadoop-3.3.4.tar.gz
sudo mv hadoop-3.3.4 /usr/local/hadoop
```

4. Setup environment variables
```sh
## java variable
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin

## hadoop variables
export HADOOP_HOME=/usr/local/hadoop
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export YARN_HOME=$HADOOP_HOME
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
export HADOOP_OPTS="$HADOOP_OPTS -Djava.library.path=$HADOOP_HOME/lib/native"
export PATH=$HADOOP_HOME/bin:$PATH
export PATH=$HADOOP_HOME/sbin:$PATH
```

5. Configure Hadoop Cluster
- etc/hadoop/hadoop-env.sh
```sh
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
```
- etc/hadoop/yarn-env.sh
```sh
JAVA_HEAP_MAX=Xmx1000m/
```
- core-site.xml 
- hdfs-site.xml
- mapred-site.xml
- yarn-site.xml

6. Create data directory
```sh
mkdir -p /usr/local/hadoop/hdfs/data
```

7. Create master and workers files
```sh
sudo vi etc/hadoop/masters
namenode
secondnm

sudo vi etc/hadoop/workers
datanode1
datanode2
datanode3
```

8. Format HDFS and start Hadoop Cluster
```sh
sudo $HADOOP_HOME/bin/hdfs namenode -format
```

### References
- [sparkbyexamples.com](https://sparkbyexamples.com/hadoop/apache-hadoop-installation/)