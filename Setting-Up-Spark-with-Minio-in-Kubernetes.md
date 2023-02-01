In this page we will go through how to setup spark cluster in kubernetes along with support for Iceberg and using Minio as the object store

## Setup Spark using Spark-Operator:

We will use the helm charts from [this repo](https://github.com/GoogleCloudPlatform/spark-on-k8s-operator) to setup spark operator, in order for us to create iceberg tables in Minio we will need to pass additional environment variables to the `SparkApplication` for that we need to enable webhooks for spark operator. Use the below command to install spark-operator ([helm](https://helm.sh/) must be installed before the below step)

```shell
helm repo add spark-operator https://googlecloudplatform.github.io/spark-on-k8s-operator
helm install my-release spark-operator/spark-operator --namespace spark-operator --set webhook.enable=true
```

The above command will deploy spark operator in `spark-operator` Kubernetes cluster namespace, `webhook.enable=true` allows us to customize spark job that we will submit to spark operator later.

Now that we have the spark operator deployed in Kubernetes we will need Minio and Iceberg compatable Spark docker container to run spark jobs successfully

## Customize Spark Docker image:

We will need to add AWS and Iceberg dependencies to the spark docker container, here is how we can do it

1. Download the lates Spark from the [official site](https://spark.apache.org/downloads.html) (At the time of this writing latest spark was 3.3.1 and Hadoop 3.3) 

2. Extract the downloaded tar file and edit the Dockerfile under `spark-RELEASE-VERSION//kubernetes/dockerfiles/spark/Dockerfile` as shown below

```docker
#
# Licensed to the Apache Software Foundation (ASF) under one or more
# contributor license agreements.  See the NOTICE file distributed with
# this work for additional information regarding copyright ownership.
# The ASF licenses this file to You under the Apache License, Version 2.0
# (the "License"); you may not use this file except in compliance with
# the License.  You may obtain a copy of the License at
#
#    http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#
ARG java_image_tag=11-jre-slim

FROM openjdk:${java_image_tag}

ARG spark_uid=185

# Before building the docker image, first build and make a Spark distribution following
# the instructions in https://spark.apache.org/docs/latest/building-spark.html.
# If this docker file is being used in the context of building your images from a Spark
# distribution, the docker build command should be invoked from the top level directory
# of the Spark distribution. E.g.:
# docker build -t spark:latest -f kubernetes/dockerfiles/spark/Dockerfile .

RUN set -ex && \
    sed -i 's/http:\/\/deb.\(.*\)/https:\/\/deb.\1/g' /etc/apt/sources.list && \
    apt-get update && \
    ln -s /lib /lib64 && \
    apt install -y bash tini libc6 libpam-modules krb5-user libnss3 procps wget && \
    mkdir -p /opt/spark && \
    mkdir -p /opt/spark/examples && \
    mkdir -p /opt/spark/work-dir && \
    touch /opt/spark/RELEASE && \
    rm /bin/sh && \
    ln -sv /bin/bash /bin/sh && \
    echo "auth required pam_wheel.so use_uid" >> /etc/pam.d/su && \
    chgrp root /etc/passwd && chmod ug+rw /etc/passwd && \
    rm -rf /var/cache/apt/*

# Add AWS and Iceberg jars to make them available to Spark applications that use Minio and Iceberg
RUN wget -P /opt/spark/jars https://repo.maven.apache.org/maven2/org/apache/iceberg/iceberg-spark-runtime-3.3_2.12/1.1.0/iceberg-spark-runtime-3.3_2.12-1.1.0.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-aws/3.3.2/hadoop-aws-3.3.2.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-common/3.3.2/hadoop-common-3.3.2.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/com/amazonaws/aws-java-sdk-bundle/1.12.172/aws-java-sdk-bundle-1.12.172.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/software/amazon/awssdk/bundle/2.17.257/bundle-2.17.257.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/software/amazon/awssdk/url-connection-client/2.17.257/url-connection-client-2.17.257.jar
# Support for S3 magic committer...
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/org/apache/spark/spark-hadoop-cloud_2.12/3.3.1/spark-hadoop-cloud_2.12-3.3.1.jar
# Bonus Nessie Jar if using Nessie Iceberg Catalog
RUN wget -P /opt/spark/jars https://repo.maven.apache.org/maven2/org/projectnessie/nessie-spark-extensions-3.3_2.12/0.45.0/nessie-spark-extensions-3.3_2.12-0.45.0.jar



COPY jars /opt/spark/jars
COPY bin /opt/spark/bin
COPY sbin /opt/spark/sbin
COPY kubernetes/dockerfiles/spark/entrypoint.sh /opt/
COPY kubernetes/dockerfiles/spark/decom.sh /opt/
COPY examples /opt/spark/examples
COPY kubernetes/tests /opt/spark/tests
COPY data /opt/spark/data

ENV SPARK_HOME /opt/spark

WORKDIR /opt/spark/work-dir
RUN chmod g+w /opt/spark/work-dir
RUN chmod a+x /opt/decom.sh

ENTRYPOINT [ "/opt/entrypoint.sh" ]

# Specify the User that the actual main process will run as
USER ${spark_uid}
```
we are basically adding this part to make Spark play nice with Minio and Iceberg out of the box

```
# Add AWS and Iceberg jars to make them available to Spark applications that use Minio and Iceberg
RUN wget -P /opt/spark/jars https://repo.maven.apache.org/maven2/org/apache/iceberg/iceberg-spark-runtime-3.3_2.12/1.1.0/iceberg-spark-runtime-3.3_2.12-1.1.0.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-aws/3.3.2/hadoop-aws-3.3.2.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-common/3.3.2/hadoop-common-3.3.2.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/com/amazonaws/aws-java-sdk-bundle/1.12.172/aws-java-sdk-bundle-1.12.172.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/software/amazon/awssdk/bundle/2.17.257/bundle-2.17.257.jar
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/software/amazon/awssdk/url-connection-client/2.17.257/url-connection-client-2.17.257.jar
# Support for S3 magic committer...
RUN wget -P /opt/spark/jars https://repo1.maven.org/maven2/org/apache/spark/spark-hadoop-cloud_2.12/3.3.1/spark-hadoop-cloud_2.12-3.3.1.jar
# Bonus Nessie Jar if using Nessie Iceberg Catalog
RUN wget -P /opt/spark/jars https://repo.maven.apache.org/maven2/org/projectnessie/nessie-spark-extensions-3.3_2.12/0.45.0/nessie-spark-extensions-3.3_2.12-0.45.0.jar
```
3. Now that we have the Docker file ready lets build the custom Spark docker images, run the below command under the `spark-RELEASE-VERSION` directory

```shell
 ./bin/docker-image-tool.sh -r spark-minio-iceberg -t 3.3.1 -p ./kubernetes/dockerfiles/spark/bindings/python/Dockerfile build
```
 Above command will create 2 Docker images `spark-minio-iceberg/spark:3.3.1` which is the base spark image on which you can run Scala based spark jobs and `spark-minio-iceberg/spark-py:3.3.1` on which you could run pyspark based spark jobs.

4. Push the images to a docker registry from which kubernetes can pull the image later

5. Create a sample pyspark application that reads the [NYC parquet data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) from Minio and saves it as a Iceberg table back into Minio

```python
from pyspark import SparkContext
from pyspark import SparkConf
from pyspark.sql import SparkSession

# adding iceberg configs
conf = (
    SparkConf()
    .set("spark.sql.extensions", "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions")
    .set("spark.sql.catalog.demo", "org.apache.iceberg.spark.SparkCatalog")
    .set("spark.sql.catalog.demo.io-impl", "org.apache.iceberg.aws.s3.S3FileIO")
    .set("spark.sql.catalog.demo.warehouse", "s3a://warehouse/k8/")
    .set("spark.sql.catalog.demo.s3.endpoint", "https://MINIO_ENDPOINT")
    .set("spark.sql.defaultCatalog", "demo")
    .set("spark.sql.catalogImplementation", "in-memory")
    .set("spark.sql.catalog.demo.type", "hadoop")
)

spark = SparkSession.builder.config(conf=conf).getOrCreate()

def load_config(spark_context: SparkContext):
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.access.key", "MINIO_ACCESS_KEY")
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.secret.key", "MINIO_SECRET_KEY")
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.endpoint", "MINIO_URI")
    # set below to false if running locally
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.connection.ssl.enabled", "true")
    # This is a must have config
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.path.style.access", "true")
    # Below configs are optional
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.attempts.maximum", "1")
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.connection.establish.timeout", "5000")
    spark_context._jsc.hadoopConfiguration().set("fs.s3a.connection.timeout", "10000")


load_config(spark.sparkContext)

# Assumes the data is already present in the Mino bucket
df = spark.read.parquet("s3a://ml-data/iceberd/data/yellow_tripdata_2021-04.parquet")
df.show()
df.write.saveAsTable("nyc.taxis")

```
6. Containerize the above python script based on the `spark-minio-iceberg/spark-py:3.3.1` image that was built earlier

```docker
FROM spark-minio-iceberg/spark-py:3.3.1

USER root

WORKDIR /app

# pyspark should be the same as the spark server version
RUN pip3 install pyspark==3.3.1

COPY main.py .
```
7. Build the image

```shell
docker build -t sample-pyspark-app .
```

8. Push the image to the docker registry to use it later in kubernetes

```shell
docker login DOCKER_REGISTRY_URL -u USERNAME -p PASSWORD
docker tag sample-pyspark-app DOCKER_REGISTRY_URL/sample-pyspark-app
docker push DOCKER_REGISTRY_URL/sample-pyspark-app
```

## Deploy Spark App in Kubernetes

Now that we have everything in place, lets deploy the sample spark application to kubernetes

```yaml
apiVersion: "sparkoperator.k8s.io/v1beta2"
kind: SparkApplication
metadata:
  name: sparkjob-test
  namespace: spark-operator
spec:
  type: Python
  pythonVersion: "3"
  mode: cluster
  image: "DOCKER_REGISTRY_URL/sample-pyspark-app"
  imagePullPolicy: Always
  # imagePullSecret: Secret
  mainApplicationFile: local:///app/main.py
  sparkVersion: "3.3.1"
  restartPolicy:
    type: OnFailure
    onFailureRetries: 3
    onFailureRetryInterval: 10
    onSubmissionFailureRetries: 5
    onSubmissionFailureRetryInterval: 20
  driver:
    cores: 1
    coreLimit: "1200m"
    memory: "512m"
    labels:
      version: 3.3.1
    serviceAccount: my-release-spark
    env:
      - name: AWS_REGION
        value: us-east-1
      - name: AWS_ACCESS_KEY_ID
        value: MINIO_ACCESS_KEY
      - name: AWS_SECRET_ACCESS_KEY
        value: MINIO_SECRET_KEY
  executor:
    cores: 1
    instances: 2
    memory: "512m"
    labels:
      version: 3.3.1
    env:
      - name: AWS_REGION
        value: us-east-1
      - name: AWS_ACCESS_KEY_ID
        value: MINIO_ACCESS_KEY
      - name: AWS_SECRET_ACCESS_KEY
        value: MINIO_SECRET_KEY
```

Deploy the YAML in Kubernetes

```shell
kubectl apply -f spark-app.yml
```
Above YAML will deploy 1 drive and 2 executors into the kubernetes cluster that will run the spark application which reads the NYC taxi parquet data from Mino and writes the Iceberg table back to Minio in `s3://warehouse/k8/` bucket

you can check that by running

```
kubectl -n spark-operator get pods
```
You will see something like below,

<img width="615" alt="image" src="https://user-images.githubusercontent.com/109769432/209717404-5eb1c9e5-dcf9-48e1-99ea-05d40424a53f.png">


If everything was successful, you should see the `s3://warehouse/k8/` have `nyc/taxis` created and have something like below

![image](https://user-images.githubusercontent.com/109769432/209239532-98a557a0-d0ee-412a-94cd-cc6d56af5b63.png) 

in `data` prefix and

![image](https://user-images.githubusercontent.com/109769432/209239645-5436111c-93bf-4967-a965-e85435538f11.png) 

in `metadata` prefix



