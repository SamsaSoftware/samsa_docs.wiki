# Change submodule branches

### Problem: 
In the samsa-stack project the backend and the frontend projects are populated according to their own "master" branch. We want to be able to update these submodules with the branches that we need. The backend branch needed is the "ktn-develop" branch and the frontend branch needed is the "vertical-grid-sorting" branch.

***
### Steps to update submodules to the correct branches
`cd samsa-stack/docker/app/backend`

`git pull`

`git checkout ktn-develop`

`cd ..`

`cd frontend`

`git pull`

`git checkout vertical-grid-sorting`

`cd -`

`git add docker/app/backend docker/app/frontend`

`git commit -m "init"`

`git submodule update --init --recursive`

A branch called Ktn develop was made in the samsa-stack, so that these submodule changes can be saved. Another possible solution is to modify the .gitmodules file in the samsa-stack folder. The file should look the following way:

![ktn_gitmodules](https://github.com/SamsaSoftware/samsa_docs/blob/main/images_for_wikis/Client_server/Ktn_set_up/ktn_gitmodules.png) 

Then we just use the following commands in the samsa-stack folder:

`git pull`

`git submodule update --init`

Location database : docker/mongodb/data/backup/

