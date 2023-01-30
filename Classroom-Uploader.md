# Services

The classroom uploader service (as well as the queue-missed, queue-janitor, and minio services) run via supervisor

The services are scheduled via cron, which is managed by ansible, playbooks are on [Vue](https://github.com/wildflowerschools/we-deployment-manifests)

## Cron Schedule

```
0 */4 * * * supervisorctl restart uploader:
0 7 * * 1,2,3,4,5 supervisorctl restart uploader-queue-missed
0 7 * * 1,2,3,4,5 supervisorctl restart uploader-queue-janitor
* * * * 1,2,3,4,5 for i in {1..6}; do /usr/bin/vid_count.sh /data/videos true & sleep 10; done
```

## Uploader Services

Configuration info can be found in: `/etc/supervisor/conf.d/upload.conf`

All services are run using a virtual environment found in `/data/uploader_venv`

### uploader service

Script to execute uploader is found in: `/data/run-uploader.sh`

This shell script runs the uploader python module. It is set to run **22** instances of the uploader service.

### uploader-queue-missed service

Script to execute uploader is found in: `/data/run-queue-missed.sh`

### uploader-queue-janitor service

Script to execute uploader is found in: `/data/run-queue-janitor.sh`

## Minio Service

Configuration info can be found in: `/etc/supervisor/conf.d/minio.conf`

This supervisor service simply runs a minio instance using:

```
/usr/bin/minio server /data --console-address ":9001"
```
