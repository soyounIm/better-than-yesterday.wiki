**Refereces**
- [gnu.org](https://www.gnu.org/software/)


## Commands
### grep
  - -B, --before-context=NUM print NUM lines of leading context
    ```console
    root@host:~:> grep -B2 blocksize hdfs-site.xml
      <name>dfs.blocksize</name>
      <value>134217728</value>
    </property>
    ```
  - -A, --after-context-NUM  print NUM lines of trailing context
    ```console
    root@host:~:> grep -A2 blocksize hdfs-site.xml

    <property>
      <name>dfs.blocksize</name>
    ```

### sed
  - s(=substitution) : sed 's/regexp/replcement/flag'
    ``` console
    root@host:~:> echo '</value>' | sed `s/<\/value>/hello/`
    hello
    ```

### awk
  - print
  - -F 

### sftp
  - sftp [-P port] [user@]host

### scp
  - scp [-P port] [user@]src_host:file1 [user@]dest_host:file2

## Shell Script
### Multi-Line Comment
  - <<{comment tag}, {comment tag}
    ```sh
    export HADOOP_HOME=/home/hadoop
    export HADOOP_MAPRED_HOME=$HADOOP_HOME
    export HADOOP_COMMON_HOME=$HADOOP_HOME
    export HADOOP_HDFS_HOME=$HADOOP_HOME
    export YARN_HOME=$HADOOP_HOME

    <<comment-tag
    export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native
    export HADOOP_OPTS="$HADOOP_OPTS -Djava.library.path=$HADOOP_HOME/lib/native"
    comment-tag

    export PATH=$HADOOP_HOME/bin:$PATH
    export PATH=$HADOOP_HOME/sbin:$PATH
    ```

## yum
### yum list installed | grep httpd
### systemctl status httpd