1. Save the yaml below into a file named docker-compose.yml (this is based on YAML file from [official Iceberg page](https://iceberg.apache.org/spark-quickstart/))

```
version: "3"

services:
  spark-iceberg:
    image: tabulario/spark-iceberg
    container_name: spark-iceberg
    build: spark/
    depends_on:
      - rest
      - minio
      - nessie
    volumes:
      - ./warehouse:/home/iceberg/warehouse
      - ./notebooks:/home/iceberg/notebooks/notebooks
    environment:
      - AWS_ACCESS_KEY_ID=admin
      - AWS_SECRET_ACCESS_KEY=password
      - AWS_REGION=us-east-1
    ports:
      - 8888:8888
      - 8080:8080
    links:
      - rest:rest
      - minio:minio
      - nessie:nessie
  rest:
    image: tabulario/iceberg-rest:0.1.0
    ports:
      - 8181:8181
    environment:
      - AWS_ACCESS_KEY_ID=admin
      - AWS_SECRET_ACCESS_KEY=password
      - AWS_REGION=us-east-1
      - CATALOG_WAREHOUSE=s3a://warehouse/wh/
      - CATALOG_IO__IMPL=org.apache.iceberg.aws.s3.S3FileIO
      - CATALOG_S3_ENDPOINT=http://minio:9000
  minio:
    image: minio/minio
    container_name: minio
    environment:
      - MINIO_ROOT_USER=admin
      - MINIO_ROOT_PASSWORD=password
    ports:
      - 9001:9001
      - 9000:9000
    command: ["server", "/data", "--console-address", ":9001"]
  mc:
    depends_on:
      - minio
    image: minio/mc
    container_name: mc
    environment:
      - AWS_ACCESS_KEY_ID=admin
      - AWS_SECRET_ACCESS_KEY=password
      - AWS_REGION=us-east-1
    entrypoint: >
      /bin/sh -c "
      until (/usr/bin/mc config host add minio http://minio:9000 admin password) do echo '...waiting...' && sleep 1; done;
      /usr/bin/mc rm -r --force minio/warehouse;
      /usr/bin/mc mb minio/warehouse;
      /usr/bin/mc policy set public minio/warehouse;
      exit 0;
      "
  dremio:
    image: dremio/dremio-oss
    container_name: dremio
    ports:
      - 9047:9047
      - 31010:31010
      - 45678:45678
    depends_on:
      - rest
      - minio
    links:
      - rest:rest
      - minio:minio
```

2. start the docker compose

   `
   docker-compose up
   `

3. Add dependency JARS required

   Enter the spark-iceberg container that is running 
   `
   docker exec -it spark-iceberg bash
   `

   we will need 3 jars in order to successfully write data/read data to S3(Minio)

   ```
   wget https://repo1.maven.org/maven2/com/amazonaws/aws-java-sdk-bundle/1.12.172/aws-java-sdk-bundle-1.12.172.jar
   wget https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-aws/3.3.2/hadoop-aws-3.3.2.jar
   wget https://repo1.maven.org/maven2/org/apache/hadoop/hadoop-common/3.3.2/hadoop-common-3.3.2.jar
   ```

4. Go to browser http://localhost:8888 

5. Launch `Iceberg - Getting Started.ipynb` and make sure all the cells are executed without any error

6. Go to Minio Console (http://localhost:9000) and make sure `warehouse` bucket has data in it
    
   
<img width="419" alt="image" src="https://user-images.githubusercontent.com/109769432/206002353-d6a40fa6-d69d-4d8d-8220-b5beafbce836.png">

7. Launch Dremio (http://localhost:9047) and create a new user

8. Add new data-source select Amazon S3

<img width="623" alt="image" src="https://user-images.githubusercontent.com/109769432/206002810-145bfeff-4cf7-4d5c-bf3a-11f133aa7809.png">

 * provide `AWS Access Key` and `AWS Access Secret` disable `Encrypt connection`
 * Add bucket `warehouse`
 * Go to `Advanced Options`
   * check `Enable compatibility mode`
   * Add following properties
     ```
      fs.s3a.path.style.access: true
      fs.s3a.endpoint: minio:9000
     ```
   * Under `Allowlisted buckets` add bucket `warehouse`
 * Click `Save`

