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

### 


## Shell Script