### Carga de archivos en HDFS

1. Carga los archivos en HDFS.

`[cloudera@quickstart actividad_4]$ hdfs dfs -ls actividad4`

> Found 1 items<br>
> -rwxrwxrwx   1 cloudera cloudera         82 2018-05-26 17:12 actividad4/carga_pig.txt

2. Subir los archivos a HDFS.

[cloudera@quickstart actividad_4]$ hdfs dfs -put carga_pig.txt actividad4

3. Validar la carga del archivo

`[cloudera@quickstart actividad_4]$ hdfs dfs -ls actividad4`

> Found 1 items<br>
> -rw-r--r--   1 cloudera cloudera         82 2018-05-27 07:22 actividad4/carga_pig.txt

***
### Ejecutar consultas en Apache Pig

1. Iniciar en modo MapReduce
[cloudera@quickstart actividad_4]$ pig -x mapreduce

El motor de ejecución aparece configurado en el log de ejecución para MapReduce.

`2018-05-27 07:30:58,056 [main] INFO  org.apache.pig.backend.hadoop.executionengine.HExecutionEngine - Connecting to hadoop file system at: hdfs://quickstart.cloudera:8020`

2. Ejecutar el comando interactivo

`grunt> employes = LOAD 'actividad4/carga_pig.txt' using PigStorage (',') AS (id:int, nombre:chararray, apellido:chararray,edad:int);`

`grunt> dump employes;`

3. El resultado es el siguiente:

* (1,humberto,alvarez,46)
* (2,ximena,cortez,42)
* (3,joaquin,alvarez,18)
* (4,javier,alvarez,20)
