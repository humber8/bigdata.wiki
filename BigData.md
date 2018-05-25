Welcome to the bigdata wiki!


Para configurar la

1. Ir a la consola Linux.

`[cloudera@quickstart ~]$ cd /etc/hue/conf.empty`

2. cambiar permisos al archivo **hue.ini**

`[cloudera@quickstart ~]$ sudo chmod 777 hue.ini`

3. editar el archivo **hue.ini**

`[cloudera@quickstart conf.empty]$ gedit hue.ini`

4. agregar las siguientes setencias en la sección [hbase]
`hbase.regionserver.thrift.http = true` <br>
`hbase.thrift.support.proxyuser = true` <br>
`hbase.thrift.security.qop = auth` <br>

