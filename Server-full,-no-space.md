Server full, no space

connect samsa staging server 

-go to /opt/registry/volume/registry/registry/docker/registry/v2/repostitories/...

-remove all files :sudo rm -R *

-restart docker daemon : sudo systemctl start docker

-rebuild all the workflows in git (ktn-test , ktn-prod , develop , master)