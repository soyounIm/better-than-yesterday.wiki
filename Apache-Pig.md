[Apache Pig Hompage](https://pig.apache.org/)

* [[Pig Latin Basics|Apache Pig]]

## Pig Latin Basics
* LOAD : read data from the file system
  ```pig
  /* 
     LOAD 'data' [USING Function][AS schema];
     - data : file or directory
     - USING Function : you can use build in function
     - AS schema : specified the data of the type by schema
  */

  data = LOAD 'my-data' USING PigStorage('\n') AS (name:chararray, age:int); -- PigStorage is default function
  ```

* DUMP : display results to screen
  ```pig
  DUMP data;
  ```

* LIMIT : limits the number of output tuples (**no guarantee which n tuples will be returned!**) 
  ```pig
  list = LIMIT data 10;
  DUMP list;
  ```

* DISTINCT : Removes duplicate tuples in a relation
  ```pig
  /* 
     DISTINCT alias [PARTITION BY partitioner] [PARALLEL number];
     - alias : name of the relation
     - PARTITION BY partitioner : specifiy the Hadoop Partitioner
     - PARALLEL number : the number of reduce tasks for MapReduce jobs
  */
  list = DISTINCT data PARALLEL 4;
  ```

