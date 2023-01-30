# Services

The classroom uploader service (as well as the queue-missed, queue-janitor, and minio services) run via supervisor

The services are scheduled via cron, which is managed by ansible, playbooks are on [wf-deployment-manifests](https://github.com/WildflowerSchools/wf-deployment-manifests).

Uploader codebase can be found at [classroom-video-uploader](https://github.com/WildflowerSchools/classroom-video-uploader).

Video pipeline process looks like this:

| Description                           | Code           | Deployment         |
|---------------------------------------|----------------|--------------------|
| Capture video on cameras | [capture_loop](https://github.com/WildflowerSchools/classroom-node/blob/main/capture/__init__.py#L79) | [capture playbook](https://github.com/WildflowerSchools/wf-deployment-manifests/blob/main/classroom_v2/ansible/playbooks/capture.yml) |
| write to `/out` as native h.264 files | [capture_loop](https://github.com/WildflowerSchools/classroom-node/blob/main/capture/__init__.py#L79) | [capture playbook](https://github.com/WildflowerSchools/wf-deployment-manifests/blob/main/classroom_v2/ansible/playbooks/capture.yml) |
| sokoban converts the videos in `/out` to mpeg4 and writes to `/data/`| [upload_loop](https://github.com/WildflowerSchools/classroom-node/blob/main/capture/__init__.py#L152) | [sokoban playbook](https://github.com/WildflowerSchools/wf-deployment-manifests/blob/main/classroom_v2/ansible/playbooks/sokoban.yml) |
| Sokobon uploads the mpeg4 to mini, located on the controlPC | [upload_loop](https://github.com/WildflowerSchools/classroom-node/blob/main/capture/__init__.py#L152) | [sokoban playbook](https://github.com/WildflowerSchools/wf-deployment-manifests/blob/main/classroom_v2/ansible/playbooks/sokoban.yml) |
| Minio stores files (S3 clone) |  | [minio playbook](https://github.com/WildflowerSchools/wf-deployment-manifests/blob/main/classroom_v2/ansible/playbooks/minio.yml) |
| classroom-video-uploader uploads mpeg4 files to video-service | [classroom-video-uploader](https://github.com/WildflowerSchools/classroom-video-uploader) | [uploader playbook](https://github.com/WildflowerSchools/wf-deployment-manifests/blob/main/classroom_v2/ansible/playbooks/uploader.yml) |
| wf-classroom-video-store stores video files in EFS and metadata in a mongoDB | [wf-classroom-video-store](https://github.com/WildflowerSchools/wf-classroom-video-store) | [kustomization for video service](https://github.com/WildflowerSchools/wf-deployment-manifests/blob/main/cloud/k8s/services/video/prod/kustomization.yaml) |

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
