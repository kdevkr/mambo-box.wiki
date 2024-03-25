```sh
2024/03/25 13:17:36.275803 [INFO] Running command /bin/sh -c /bin/file -m /opt/elasticbeanstalk/config/private/beanstalk-magic -b --mime-type /opt/elasticbeanstalk/deployment/app_source_bundle
2024/03/25 13:17:36.278182 [INFO] application/zip

2024/03/25 13:17:36.278201 [INFO] app source bundle is zip file ...
2024/03/25 13:17:36.278208 [INFO] extracting /opt/elasticbeanstalk/deployment/app_source_bundle to /var/app/staging/
2024/03/25 13:17:36.278225 [INFO] Running command /bin/sh -c /usr/bin/unzip -q -o /opt/elasticbeanstalk/deployment/app_source_bundle -d /var/app/staging/
2024/03/25 13:17:36.281737 [INFO] finished extracting /opt/elasticbeanstalk/deployment/app_source_bundle to /var/app/staging/ successfully
2024/03/25 13:17:36.281755 [INFO] Executing instruction: RunAppDeployPreBuildHooks
2024/03/25 13:17:36.281767 [WARN] skipping hooks scripts under /opt/elasticbeanstalk/hooks/
2024/03/25 13:17:36.281788 [INFO] Executing platform hooks in .platform/hooks/prebuild/
2024/03/25 13:17:36.281840 [INFO] Following scripts will be executed in order: [01_docker_login.sh]
2024/03/25 13:17:36.281850 [INFO] Try add execution permission
2024/03/25 13:17:36.281857 [INFO] Adding execute mode to file, original mode is 420
2024/03/25 13:17:36.281877 [INFO] Running command /bin/sh -c file -b /var/app/staging/.platform/hooks/prebuild/01_docker_login.sh
2024/03/25 13:17:36.284646 [INFO] POSIX shell script, ASCII text executable

2024/03/25 13:17:36.284662 [INFO] Running script: .platform/hooks/prebuild/01_docker_login.sh
2024/03/25 13:17:38.102441 [INFO] Finished running scripts in /var/app/staging/.platform/hooks/prebuild
2024/03/25 13:17:38.102461 [INFO] Executing instruction: Generate environment file
2024/03/25 13:17:38.102609 [INFO] Executing instruction: Docker Specific Build Application
2024/03/25 13:17:38.102631 [INFO] start build docker app
2024/03/25 13:17:38.102810 [INFO] generate dockerfile with the image and ports from Dockerrun.aws.json
2024/03/25 13:17:38.102875 [INFO] fetching image and ports
2024/03/25 13:17:38.105153 [INFO] fetching image names from Dockerfile /var/app/staging/Dockerfile
...

2024/03/25 13:18:04.455080 [INFO] CommandService Response: {"status":"SUCCESS","api_version":"1.0","results":[{"status":"SUCCESS","msg":"Engine execution has succeeded.","returncode":0,"events":[{"msg":"Instance deployment completed successfully.","timestamp":1711372684455,"severity":"INFO"}]}]}
```
