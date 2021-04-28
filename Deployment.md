1. cd samsa-stack
2. git pull --rebase origin ktn-test
3. authetication into github: username & personal token (how to get personal token -> [https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token](https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token))
4. sudo make start
 1.- if the app won't work then enter in container(sudo docker exec -it samsa-stack bash) and run this: chmod -R 777 app/backend/app/data

How to stop apache :
1. apachectl stop
2. sudo apt-get autoremove
3. sudo rm -rf /etc/apache2

