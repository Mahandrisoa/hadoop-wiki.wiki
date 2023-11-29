[[_TOC_]]


### Prérequis: 
- JDK 11 `jdk-11.0.21_windows-x64_bin.exe`
- Microsoft visual c++ 2010 `vcredist_x64.exe` 

#### Installation 
Extraction du package vers `%HADOOP_HOME%`
Ajout des packages `winutils\bin dans %HADOOP_HOME%\bin`
Configuration des fichiers : 

#### Variables d'environnement
Ajout des variables d'environnement système : 

```
HADOOP_HOME=C:\Hadoop
HADOOP_INSTALL=%HADOOP_HOME%  
HADOOP_MAPRED_HOME=%HADOOP_HOME%  
HADOOP_COMMON_HOME=%HADOOP_HOME%
HADOOP_HDFS_HOME=%HADOOP_HOME%  
YARN_HOME=%HADOOP_HOME%  
HADOOP_COMMON_LIB_NATIVE_DIR=%HADOOP_HOME%\lib\native  
HADOOP_OPTS="-Djava.library.path=%HADOOP_HOME%\lib\native"
```
Ajout dans Path `%HADOOP_HOME%\bin` et `%HADOOP_HOME%\sbin`

#### Vérification 
`hadoop version`
Nous devons obtenir le retour suivant : 

```
PS C:\Users\REA0634> hadoop version
Hadoop 3.3.5
Source code repository https://github.com/apache/hadoop.git -r 706d88266abcee09ed78fbaa0ad5f74d818ab0e9
Compiled by stevel on 2023-03-15T15:56Z
Compiled with protoc 3.7.1
From source with checksum 6bbd9afcf4838a0eb12a5f189e9bd7
This command was run using /C:/Hadoop/share/hadoop/common/hadoop-common-3.3.5.jar
```

### Configurations 
Edit `%HADOOP_HOME%\etc\hadoop\core-site.xml`

```
<configuration>
	<property>
		<name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
    <property>
        <name>hadoop.tmp.dir</name>
        <value>/home/hdoop/tmpdata</value>
        <description>A base for other temporary directories</description>
    </property>
</configuration>
```

Edit `%HADOOP_HOME%\etc\hadoop\hdfs-site.xml`

```
<configuration>
	<!-- Réplication : Nombre de copies de chaque bloc de données -->
	<property>
	    <name>dfs.replication</name>
            <value>1</value>
	    <description>Nombre par défaut de réplications pour les blocs HDFS </description>
    </property>
	<!-- Chemin du NameNode : Là où les métadonnées HDFS sont stockées -->
    <property>
        <name>dfs.namenode.name.dir</name>
        <value>file:///D:/hadoop/data/namenode</value>
        <description>Chemin du répertoire où le NameNode stocke les métadonnés du système de fichiers.</description>
    </property>
	<!-- Chemin du DataNode : Là où les données HDFS sont rééllement stockées -->
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>file:///D:/hadoop/data/datanode</value>
        <description>Chemin du répertoire où le DataNode stocke les blocs HDFS.</description>
    </property>
	
	<!-- Autres propriétés pouvant être ajoutées ici en fonction des besoins -->
</configuration>
```

Edit `%HADOOP_HOME%\etc\hadoop\mapred-site.xml`


```
<configuration>
	<property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
</configuration>
```

Edit `%HADOOP_HOME%\etc\hadoop\yarn-site.xml`

```
<configuration>
	<property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
	<property>
		<name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
		<value>org.apache.hadoop.mapred.ShuffleHandler</value>
	</property>
	<property>
		<name>yarn.resourcemanager.hostname</name>
		<value>127.0.0.1</value>
	</property>
	<property>
		<name>yarn.acl.enable</name>
		<value>0</value>
	</property>
	<property>
		<name>yarn.nodemanager.env-whitelist</name>
		<value>JAVA_HOME,HADOOP_COMMON_HOME,HADOOP_HDFS_HOME,HADOOP_CONF_DIR,CLASSPATH_PERPEND_DISTCACHE,HADOOP_YARN_HOME,HADOOP_MAPRED_HOME</value>
	</property>
</configuration>
```

### Lancement de Hadoop
`hdfs namenode -format`

`%HADOOP_HOME%\sbin\start-dfs.cmd`

`%HADOOP_HOME%\sbin\start-yarn.cmd`

http://localhost:9870/explorer.html#/