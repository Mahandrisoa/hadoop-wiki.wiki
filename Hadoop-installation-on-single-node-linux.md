Welcome to the hadoop-wiki wiki!

## Références 
[Hadoop Installation Guide Step by Step | How to install Hadoop on ubuntu | Installing Hadoop local](https://www.youtube.com/watch?v=Ih5cuJYYz6Y&t=614s) 

## Prérequis

### Java installation   
Installati_on de Java  
```bash
sudo apt update
```  
```bash
sudo apt install openjdk-8-jdk -y
```  

Vérifier l'installation  
```bash
java -version; javac -version
```  

  
### Openssh server et client installation   
```bash
sudo apt install openssh-server openssh-client -y
```

### Utilisateur hdoop  
```bash
sudo adduser hdoop
```  

Add hdoop user in sudo group   
```bash
sudo adduser hdoop sudo
```  

Switch to the hadoop user  
```bash
su - hdoop
```  

Generate a key for ssh connection with the current hdoop user  
```bash
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
```   

Add the public key to authorized_keys  
```bash
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
``` 

Change the authorization for the ssh authorization   
```bash
chmod 0600 ~/.ssh/authorized_keys
```   

Try ssh connection to localhost with hdoop user    
![image](https://github.com/Mahandrisoa/hadoop-wiki/assets/25299668/ecf0d446-0a92-4f8a-b783-166b469d0c2f)



## Installation 
In this installation we are installing verions 3.3.6 of hadoop.  
### Downloading hadoop  
```shell 
wget https://downloads.apache.org/hadoop/common/hadoop-3.2.1/hadoop-3.2.1.tar.gz
```

### Unzip and verify  
```shell 
tar xzf hadoop-3.3.6.tar.gz
```  
```shell 
ls -lrt
```  
you should have such result :   
![image](https://github.com/Mahandrisoa/hadoop-wiki/assets/25299668/728bce58-4a88-4849-95be-be055d35aaf2)
 
### Configuration  
#### 1. **.bashrc**  
Edit ~/.bashrc    
```shell 
nano ~/.bashrc
```

sudo nano .bashrc
#Add below lines in this file

#Hadoop Related Options  
```shell 
export HADOOP_HOME=/home/hdoop/hadoop-3.3.6
export HADOOP_INSTALL=$HADOOP_HOME  
export HADOOP_MAPRED_HOME=$HADOOP_HOME  
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME  
export YARN_HOME=$HADOOP_HOME  
export HADOOP_COMMON_LIB_NATIVE_DIR=$HADOOP_HOME/lib/native  
export PATH=$PATH:$HADOOP_HOME/sbin:$HADOOP_HOME/bin  
export HADOOP_OPTS="-Djava.library.path=$HADOOP_HOME/lib/native"
```    

#JAVA_HOME
```shell 
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```  

charger les variables d'environnement  
```shell 
source ~/.bashrc
```  

2.**Hadoop-env.sh file**   
Add below line in this file in the end of `$HADOOP_HOME/etc/hadoop/hadoop-env.sh` file    

```shell 
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
``` 

  
3. **core-site.xml**  
```shell 
nano $HADOOP_HOME/etc/hadoop/core-site.xml
```

Add following  
```xml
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

4. **hdfs-site.xml**  
```shell 
nano $HADOOP_HOME/etc/hadoop/hdfs-site.xml
```      
```xml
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
                <value>/home/hdoop/dfsdata/namenode</value>
                <description>Chemin du répertoire où le NameNode stocke les métadonnés du système de fichiers.</description>
        </property>

        <!-- Chemin du DataNode : Là où les données HDFS sont rééllement stockées -->
        <property>
                <name>dfs.datanode.data.dir</name>
                <value>/home/hdoop/dfsdata/datanode</value>
                <description>Chemin du répertoire où le DataNode stocke les blocs HDFS.</description>
        </property>

        <!-- Autres propriétés pouvant être ajoutées ici en fonction des besoins -->
</configuration>
```

4. **mapred-site.xml**  
```shell 
nano $HADOOP_HOME/etc/hadoop/mapred-site.xml
```  

```xml
<configuration>
        <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
        </property>
</configuration>
```

5. **yarn-site.xml**  
```shell 
nano $HADOOP_HOME/etc/hadoop/yarn-site.xml
```   

```xml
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

Launching Hadoop
==================================
Utiliser cette commande pour initialiser le système de fichier distribué HDFS lors de la première configuration d'un cluster Hadoop.  
```shell 
hdfs namenode -format
```
```shell
./start-dfs.sh
```