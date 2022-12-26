In this page we will go through how to setup Dremio-OSS along with Minio in kubernetes cluster. We will assume here the Minio and Kubernetes cluster is up and running and focus on setting up Dremio.

## Configuring Dremio for Minio

We will use the Helm charts from [here](https://github.com/dremio/dremio-cloud-tools/tree/master/charts/dremio_v2) to setup Dremio-OSS, we will need to modify certain values in [values.yaml](https://github.com/dremio/dremio-cloud-tools/blob/master/charts/dremio_v2/values.yaml) file for Dremio to work with Minio

### Update distribution storage

These are the options supported by Dremio local (<21.0.0 only), aws, azure, gcp, or azureStorage. We will set the `distStorage` to `aws` in order to  make use of Minio object storage as shown below

```yaml
distStorage:
  type: "aws"
```

### Add AWS credentials

Within `distStorage` we need to add specify `authentication` which could be accessKeySecret, instanceMetadata, or awsProfile for this setup we will use `accessKeySecret` and `bucketName` is required where Dremio will store metadata and other informations as shown below

```yaml
aws:
    bucketName: "dremio-bucket"
    path: "/"
    credentials:
     accessKey: "MINIO_ACCESS_KEY"
     secret: "MINIO_SECRET_KEY"
```

### Add Extra properties

In order for Dremio to know which endpoint to access and let Dremio know this S3 compatible object store and not the actual s3 we need to specify additional properties as show below,

```yaml
    extraProperties: |
     <property>
       <name>fs.s3a.endpoint</name>
       <value>MINIO_ENDPOINT</value>
     </property>
     <property>
       <name>fs.s3a.path.style.access</name>
       <value>true</value>
     </property>
     <property>
       <name>dremio.s3.compat</name>
       <value>true</value>
     </property>
```

* `fs.s3a.endpoint` - used to specify Minio endpoint (required)
* `fs.s3a.path.style.access` - path style set to true for access objects (required)
* `dremio.s3.compat` - to let Dremio know this setup is based on S3 compatible object store and not the actual S3 (required)


Our Final yaml for `distStorage` will look like as shown below

```yaml
distStorage:
  type: "aws"
  aws:
    bucketName: "dremio-bucket"
    path: "/"
    authentication: "accessKeySecret"
    credentials:
     accessKey: "MINIO_ACCESS_KEY"
     secret: "MINIO_SECRET_KEY"
    extraProperties: |
     <property>
       <name>fs.s3a.endpoint</name>
       <value>ns-3.ic.min.dev</value>
     </property>
     <property>
       <name>fs.s3a.path.style.access</name>
       <value>true</value>
     </property>
     <property>
       <name>dremio.s3.compat</name>
       <value>true</value>
     </property>
```

On top of this you can further customize the Dremio with additional properties like CPU/Memory etc which we will not cover here.

## Deploy Dremio in Kubernetes

Now that we have the right `values.yaml` file, we can install using the Helm charts

```shell
 helm install <release-name> dremio_v2 -f values.yaml
```

The above command will deploy the Dremio in the kubernetes `default` namespace, you can use `--namespace` to specify the namespace explicitly during the installation.

You can check the installation progress using the below command
```shell
kubectl get pods
```

Use the below command to see the status if the pod is in pending for longer than expected
```shell
kubectl describe pods <pod-name>
```

## Access Dremio

Lets port forward the `dremio-client` service to access Dremio

```shell
kubectl -n default port-forward svc/dremio-client 9047
```

Now you can access the Dremio in your web browser via http://localhost:9047, for the first time you will be asked to create new user


## Setup Dremio to access data from Minio

Once you are logged into Dremio the next step is to add new data source

<img width="714" alt="image" src="https://user-images.githubusercontent.com/109769432/209489386-b135c63b-5ce1-40bb-89d8-e04f364afe7a.png">

From the datasource select Amazon S3

<img src="https://user-images.githubusercontent.com/109769432/209489583-8c22cb0d-ad23-4f71-a723-be0a34e73c0d.png" width=50% height=50%>

Fill in the details as shown below

<img width="1022" alt="image" src="https://user-images.githubusercontent.com/109769432/209489891-06b6d88b-444f-4542-9769-485e1963bbc6.png">

Then go to the Advanced options and check `Enable compatibility mode` option add following connection properties

* `fs.s3a.endpoint - MINIO_ENDPOINT`
* `fs.s3a.path.style.access - true`

<img width="1197" alt="image" src="https://user-images.githubusercontent.com/109769432/209490033-3ac2b0a5-e124-4211-86e1-c1738f24cc56.png">


You can further add additional customizations in the above page, after you are done hit save. You should have something like below

<img src="https://user-images.githubusercontent.com/109769432/209490228-57ddbc99-ba06-46a5-b385-77759c8180cc.png" width=35% height=35%>

If you have iceberg/parquet based data in your Minio bucket traverse to that part in Dremio UI, it should automatically be able to recognize the formal and lets you save the table

<img width="1192" alt="image" src="https://user-images.githubusercontent.com/109769432/209490329-32d71b6d-2d22-4b27-bd8b-8529d888163b.png">

You can hit save and start performing CRUD operations on your table.