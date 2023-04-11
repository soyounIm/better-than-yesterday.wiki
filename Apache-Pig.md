[Apache Pig Hompage](https://pig.apache.org/)

## Pig Latin Basics
* LOAD : read data from the file system
  ```pig
  /* 
     LOAD 'data' [USING Function][AS schema];
     - data : file or directory
     - USING Function : you can use build in function or User Defined Function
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
* STORE : store results to file system
  ```pig
  /*
     STORE alias INTO 'directory' [USING function];
     - directory : storage directory - if it is already exists, the STORE operation will fail
     - USING function : you can use build in function or User Defined Function
  */
  STORE result INTO 'my-data/result';
  ```
 * ORDER BY : sorts a relation based on one or more fields
  ```pig
  /*
      result = ORDER alias BY { * [ASC|DESC] | field_alias [ASC|DESC] [, field_alias [ASC|DESC] …] } [PARALLEL n];
      - ASC : ascending order
      - DESC : descending order
      - PARALLEL n : the number of reduce tasks
  */
  ordered_list = ORDER my-data BY name;
  ```
 * FILTER : select tuples from a relation base on some condition
  ```pig
  /*
      result = FILTER relation  BY condition;
      - condition : boolean condition
  */
  result = FILTER my-data BY name is null AND age > 20;
  ```

 * GROUP/COGROUP : group the data in one or more relation ([doc](https://pig.apache.org/docs/latest/basic.html#group))
  ```pig
  /*
      alias = GROUP alias { ALL|BY expression} [,alias ALL|BY expression …]
      - alias : name of relation
      - 
  */
  result = FILTER my-data BY name is null AND age > 20;
  ```
## Built in Functions
* COUNT : number of elements in a bag ([doc](https://pig.apache.org/docs/r0.16.0/func.html#count))
  - COUNT requires a preceding GROUP ALL statement and GROUP BY statement
  - COUNT function ignores nulls. If you want to include NULL values in the count computation, use [COUNT_STAR](https://pig.apache.org/docs/r0.16.0/func.html#count-star)
  ```pig
  list = LOAD 'my-data' USING PigStorage('\n') AS (name:chararray, age:int);
  list_group = GROUP list ALL;
  count = FOREACH list_group GENERATE COUNT(list);
  ```
* REPLACE : replaces existing characters in a string with new characters ([doc](https://pig.apache.org/docs/r0.16.0/func.html#replace))
  ```pig
  /* 
    REPLACE(string, 'regExp', 'newChar');
    - string : the string to be updated
    - 'regExp' : regular expression or string that you want to replace
    - 'newChar' : new characters replacing the existing characters
  */
  REPLACE('He324l34lo 324Wor3l0d', '[^a-zA-Z\s]+', ''); -- Hello World
  ```