Server full, no space

connect samsa staging server 

-go to /opt/registry/volume/registry/registry/docker/registry/v2/repositories/...

-remove all files :sudo rm -R *

-go to /opt/registry/volume/registry/registry/docker/registry/v2/blobs/...
 
-remove all files :sudo rm -R *

-restart docker daemon : sudo systemctl restart docker

-rebuild all the workflows in git (ktn-test , ktn-prod , develop , master)