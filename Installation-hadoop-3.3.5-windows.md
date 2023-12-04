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
        <value>hdfs://10.3.36.95:9000</value>
    </property>
    <property>
        <name>hadoop.tmp.dir</name>
        <value>file:///D:/hadoop/data/tmpdata</value>
        <description>A base for other temporary directories</description>
    </property>
	<!-- namenode signature secret file. -->
	<property>
		<name>hadoop.http.authentication.signature.secret.file</name>
		<value>D:/hadoop/security/hadoop-http-auth-signature-secret</value>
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
        <value>file:///D:/hadoop/data/namenode/metadata1,file:///D:/hadoop/data/namenode/metadata2</value>
        <description>Chemin du répertoire où le NameNode stocke les métadonnés du système de fichiers.</description>
    </property>
	<!-- Chemin du DataNode : Là où les données HDFS sont rééllement stockées -->
    <property>
        <name>dfs.datanode.data.dir</name>
        <value>file:///D:/hadoop/data/datanode</value>
        <description>Chemin du répertoire où le DataNode stocke les blocs HDFS.</description>
    </property>
	<!-- Port RPC par défault du NameNode : default 8020 -->
	<property>
        <name>dfs.namenode.rpc-address</name>
        <value>0.0.0.0:9000</value>
        <description>Port RPC par défaut du NameNode.</description>
    </property>
	<!-- Port d'écoute Web du NameNode -->
	<property>
        <name>dfs.namenode.http-address</name>
        <value>0.0.0.0:9870</value>
        <description>L'adresse et le port de base sur lesquels l'interface utilisateur Web dfs NameNode écoutera.</description>
    </property>
	<!-- Port de transfert de données du DataNode -->
	<property>
        <name>dfs.datanode.address</name>
        <value>0.0.0.0:9866</value>
        <description>L'adresse du serveur DataNode et le port pour le transfert de données.</description>
    </property>
	<!-- Port du serveur HTTP DataNode -->
	<property>
        <name>dfs.datanode.http.address</name>
        <value>0.0.0.0:9864</value>
        <description>L'adresse et le port du serveur HTTP DataNode.</description>
    </property>
	<!-- Port et adresse IPC du serveur DataNode -->
	<property>
        <name>dfs.datanode.ipc.address</name>
        <value>0.0.0.0:9867</value>
        <description>L'adresse et le port du serveur DataNode IPC.</description>
    </property>
	<!-- datanode signature secret file. -->
	<property>
		<name>dfs.http.authentication.signature.secret.file</name>
		<value>D:/hadoop/security/hadoop-http-auth-signature-secret</value>
	</property>
	<!-- Activation de la protection CSRF -->
	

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

hadoop-env.cmd
```
@echo off
@rem Licensed to the Apache Software Foundation (ASF) under one or more
@rem contributor license agreements.  See the NOTICE file distributed with
@rem this work for additional information regarding copyright ownership.
@rem The ASF licenses this file to You under the Apache License, Version 2.0
@rem (the "License"); you may not use this file except in compliance with
@rem the License.  You may obtain a copy of the License at
@rem
@rem     http://www.apache.org/licenses/LICENSE-2.0
@rem
@rem Unless required by applicable law or agreed to in writing, software
@rem distributed under the License is distributed on an "AS IS" BASIS,
@rem WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
@rem See the License for the specific language governing permissions and
@rem limitations under the License.

@rem Set Hadoop-specific environment variables here.

@rem The only required environment variable is JAVA_HOME.  All others are
@rem optional.  When running a distributed configuration it is best to
@rem set JAVA_HOME in this file, so that it is correctly defined on
@rem remote nodes.

@rem The java implementation to use.  Required.
set JAVA_HOME=%JAVA_HOME%

@rem The jsvc implementation to use. Jsvc is required to run secure datanodes.
@rem set JSVC_HOME=%JSVC_HOME%

@rem set HADOOP_CONF_DIR=

@rem Extra Java CLASSPATH elements.  Automatically insert capacity-scheduler.
if exist %HADOOP_HOME%\contrib\capacity-scheduler (
  if not defined HADOOP_CLASSPATH (
    set HADOOP_CLASSPATH=%HADOOP_HOME%\contrib\capacity-scheduler\*.jar
  ) else (
    set HADOOP_CLASSPATH=%HADOOP_CLASSPATH%;%HADOOP_HOME%\contrib\capacity-scheduler\*.jar
  )
)

@rem The maximum amount of heap to use, in MB. Default is 1000.
@rem set HADOOP_HEAPSIZE=
@rem set HADOOP_NAMENODE_INIT_HEAPSIZE=""

@rem Extra Java runtime options.  Empty by default.
@rem set HADOOP_OPTS=%HADOOP_OPTS% -Djava.net.preferIPv4Stack=true

@rem Command specific options appended to HADOOP_OPTS when specified
if not defined HADOOP_SECURITY_LOGGER (
  set HADOOP_SECURITY_LOGGER=INFO,RFAS
)
if not defined HDFS_AUDIT_LOGGER (
  set HDFS_AUDIT_LOGGER=INFO,NullAppender
)

set HADOOP_NAMENODE_OPTS=-Dhadoop.security.logger=%HADOOP_SECURITY_LOGGER% -Dhdfs.audit.logger=%HDFS_AUDIT_LOGGER% %HADOOP_NAMENODE_OPTS%
@rem set HADOOP_DATANODE_OPTS=-Dhadoop.security.logger=ERROR,RFAS %HADOOP_DATANODE_OPTS%
set HADOOP_DATANODE_OPTS=-Dhadoop.http.filter.initializers=org.apache.hadoop.security.HttpCrossOriginFilterInitializer %HADOOP_DATANODE_OPTS%

set HADOOP_SECONDARYNAMENODE_OPTS=-Dhadoop.security.logger=%HADOOP_SECURITY_LOGGER% -Dhdfs.audit.logger=%HDFS_AUDIT_LOGGER% %HADOOP_SECONDARYNAMENODE_OPTS%

@rem The following applies to multiple commands (fs, dfs, fsck, distcp etc)
set HADOOP_CLIENT_OPTS=-Xmx512m %HADOOP_CLIENT_OPTS%
@rem set HADOOP_JAVA_PLATFORM_OPTS="-XX:-UsePerfData %HADOOP_JAVA_PLATFORM_OPTS%"

@rem On secure datanodes, user to run the datanode as after dropping privileges
set HADOOP_SECURE_DN_USER=%HADOOP_SECURE_DN_USER%

@rem Where log files are stored.  %HADOOP_HOME%/logs by default.
@rem set HADOOP_LOG_DIR=%HADOOP_LOG_DIR%\%USERNAME%

@rem Where log files are stored in the secure data environment.
set HADOOP_SECURE_DN_LOG_DIR=%HADOOP_LOG_DIR%\%HADOOP_HDFS_USER%

@rem
@rem Router-based HDFS Federation specific parameters
@rem Specify the JVM options to be used when starting the RBF Routers.
@rem These options will be appended to the options specified as HADOOP_OPTS
@rem and therefore may override any similar flags set in HADOOP_OPTS
@rem
@rem set HADOOP_DFSROUTER_OPTS=""
@rem

@rem The directory where pid files are stored. /tmp by default.
@rem NOTE: this should be set to a directory that can only be written to by 
@rem       the user that will run the hadoop daemons.  Otherwise there is the
@rem       potential for a symlink attack.
set HADOOP_PID_DIR=%HADOOP_PID_DIR%
set HADOOP_SECURE_DN_PID_DIR=%HADOOP_PID_DIR%

@rem A string representing this instance of hadoop. %USERNAME% by default.
set HADOOP_IDENT_STRING=%USERNAME%

```
### Lancement de Hadoop
`hdfs namenode -format`

`%HADOOP_HOME%\sbin\start-dfs.cmd`

`%HADOOP_HOME%\sbin\start-yarn.cmd`

http://localhost:9870/explorer.html#/