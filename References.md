## Notepad++ Unix Line Endings
For Dockerfiles or .sh scripts if you edit them in Notepad++ make sure they have Unix line endings:
```
Edit > EOL Conversion > UNIX Format
```

Also change the Notepad++ preferences to default to that under `Settings -> Preferences -> New Document`.

## Apache Zeppelin
When I want to do some analysis and graphing on the [Job Postings I have scraped](https://github.com/JohnnyFoulds/scrape-indeed/tree/master/ScrapeJobPostings/output) have a look at the [From Idea to Product: Customer Profiling in Apache Zeppelin with PySpark](https://www.youtube.com/watch?v=K2ZMU2VV9OM) video for some ideas how Zeppelin is used which is what I also had originally planned.

### Notebook storage in git
When I start working with Zeppelin I will want to version control my Notebooks, refer to the following on how it is configured:
https://zeppelin.apache.org/docs/0.7.0/storage/storage.html

Also refer to the following on specifically setting it up for GitHub which is what I would want to use:
https://community.hortonworks.com/articles/149437/how-to-store-zeppelin-notes-in-github-repo.html

## Distributed Environment
For setting up Apache Spark in distributed review the relevant section on the [Apache Spark Fundamentals](https://app.pluralsight.com/player?course=apache-spark-fundamentals&author=justin-pihony&name=apache-spark-fundamentals-m4&clip=0&mode=live) course on how the get started on this.

### Docker Standalone Cluster
The following article covers creating Standalone Apache Spark Cluster in Docker containers:
https://medium.com/@marcovillarreal_40011/creating-a-spark-standalone-cluster-with-docker-and-docker-compose-ba9d743a157f

Also refer to the project structure that was used which may be relevant to the current project:
[[https://miro.medium.com/max/700/1*QHJhTnHIb_T6BbHpWe9RYQ.png]]

The GitHub repository is located here:
https://github.com/mvillarrealb/docker-spark-cluster

### Cloudera Docker Container
As an alternative to trying to build all this manually, and if you still want to use Docker Containers, you could use the [Cloudera QuickStart Image](https://www.cloudera.com/documentation/enterprise/5-6-x/topics/quickstart_docker_container.html).

### HDInsight
Have a look at the [Microsoft Azrue Quickstart](https://docs.microsoft.com/en-us/azure/hdinsight/spark/apache-spark-jupyter-spark-sql) on how to create a Spark cluster on Azure.

Also look at the [Azure CLI](https://markheath.net/post/create-configure-vm-azure-cli) to write a PowerShell script that can be re-used and reduce the amount of manual steps that need to be performed.

A good idea would also be to look at the [HDInsight Deep Dive: Storm, HBase, and Hive](https://app.pluralsight.com/library/courses/hdinsight-deep-dive-storm-hbase-hive/) course to just get an overview of HDInsight, although this course might be a bit outdated.

## Web References
- Apache Spark Home Page - https://spark.apache.org/
- Demo: Installing Spark 2 - https://app.pluralsight.com/player?course=spark-2-getting-started&author=janani-ravi&name=805f8d03-1d30-4a11-9057-fe6c4260acca&clip=5&mode=live
- Installing Scala and Spark on Ubuntu - https://medium.com/@josemarcialportilla/installing-scala-and-spark-on-ubuntu-5665ee4b62b1
- Installing Apache Spark on Ubuntu - https://medium.com/devilsadvocatediwakar/installing-apache-spark-on-ubuntu-8796bfdd0861
- Ubuntu install apache spark via apt-get - https://stackoverflow.com/questions/45276984/ubuntu-install-apache-spark-via-apt-get
- Installing Apache Spark on Ubuntu 17.10 - https://linuxhint.com/install-apache-spark-ubuntu-17-10/
- How to Install Spark on Ubuntu - https://www.knowledgehut.com/blog/big-data/install-spark-on-ubuntu
- Install Zeppelin in Ubuntu systems - https://gist.github.com/pratos/b2e2937106980a867d0558cba46241b1
- Dockerfile for apache/zeppelin - https://hub.docker.com/r/apache/zeppelin/dockerfile
- Spark Cluster with Docker & docker-compose - https://github.com/mvillarrealb/docker-spark-cluster
- Running Apache Zeppelin On Docker - http://bigdatums.net/2017/02/26/running-apache-zeppelin-on-docker/
- Docker Image for Apache Zeppelin Releases - http://zeppelin.apache.org/docs/0.8.0/setup/deployment/docker.html
- Building a Graph Data Pipeline With Zeppelin Spark and Neo4j - https://towardsdatascience.com/building-a-graph-data-pipeline-with-zeppelin-spark-and-neo4j-8b6b83f4fb70
- Deploy to an Azure Web App for Containers - https://docs.microsoft.com/en-us/azure/devops/pipelines/apps/cd/deploy-docker-webapp?view=azure-devops
- Tutorial: Build a custom image and run in App Service from a private registry - https://docs.microsoft.com/en-us/azure/app-service/containers/tutorial-custom-docker-image
- Use Apache Zeppelin notebooks with Apache Spark cluster on Azure HDInsight - https://docs.microsoft.com/en-us/azure/hdinsight/spark/apache-spark-zeppelin-notebook