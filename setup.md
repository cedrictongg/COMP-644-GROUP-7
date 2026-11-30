# Setup

Delete cluster to ensure nothing exists.
```
gcloud dataproc clusters delete comp644-project --project=comp-644 --region=us-central1 --quiet
```

Create cluster.
```
gcloud dataproc clusters create comp644-project \
  --project=comp-644 \
  --region=us-central1 \
  --num-masters=1 \
  --master-machine-type=n2-standard-4 \
  --master-boot-disk-size=50 \
  --worker-machine-type=n1-standard-2 \
  --worker-boot-disk-size=100 \
  --num-workers=2 \
  --image-version=2.2 \
  --optional-components=JUPYTER \
  --enable-component-gateway \
  --stop-max-idle=1h \
  --delete-max-age=24h
```

Run below to verify:
```
gcloud dataproc clusters describe comp644-project \
  --project=comp-644 \
  --region=us-central1 \
  --format="yaml(status.state,config.masterConfig.machineTypeUri,config.workerConfig.machineTypeUri,config.workerConfig.numInstances,config.softwareConfig.imageVersion)"
```

To resume:
```
gcloud dataproc clusters start comp644-project \
  --project=comp-644 \
  --region=us-central1
```

Select Jupyter Lab and create PySpark Lab
```
gcloud dataproc clusters describe comp644-project \
  --project=comp-644 \
  --region=us-central1 \
  --format="yaml(config.endpointConfig.httpPorts)"
```