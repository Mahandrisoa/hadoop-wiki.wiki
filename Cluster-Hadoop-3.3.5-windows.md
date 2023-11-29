Vérifier les [prérequis](https://devops.eaudazur.com/REA-Collection/BigData/_wiki/wikis/BigData.wiki/128/Installation-hadoop-3.3.5-windows?anchor=pr%C3%A9requis%3A) 

Reprendre l'installation de Hadoop sur les noeuds worker. 

Ajout des packages winutils\bin dans %HADOOP_HOME%\bin

Ajouter les variables d'environnement

Vérifier les répertoires de données `D:\hadoop\data\namenode` et `D:\hadoop\data\datanode`

### Configuration 
Reprendre les fichiers de configuration

```
%HADOOP_HOME%\etc\hadoop\core-site.xml
%HADOOP_HOME%\etc\hadoop\hdfs-site.xml
%HADOOP_HOME%\etc\hadoop\mapred-site.xml
%HADOOP_HOME%\etc\hadoop\yarn-site.xml
```

Vérifier la liste des worker inscrits depuis le fichier `%HADOOP_HOME%/etc/hadoop/worker` du namenode
Ajouter les ip ou domaines %HADOOP_HOME%/etc/hadoop/worker

```
22-REA-P-0047 -- namenode à la fois datanode
REA-VMNT120APP -- datanode
```

Ouverture des flux
Pour le noeud master, ouvrir le port `9000` en entrant

## Lancement de Hadoop
Depuis le namenode : `hdfs namenode -format`
`%HADOOP_HOME%\sbin\start-dfs.cmd`