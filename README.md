## Дано:
##### server01  (ip: 10.10.11.5) - `vps debian 12`
##### tags: staging - `gitlab runner с тегом установленным на отдельной vps`
##### /srv/pet-project - `директория проекта`

###  1. Напишите ansible-role которая установит на server01 docker и напишите команду по запуску роли на конкретным ip 

#####  ** (по желанию) Добавьте в cicd job которая установит ansible-role из приватного репозитория ansible-galaxy  
** ```https://mytestgit.io/blablabla/docker_instal.git```

### 2. Напишите cicd в котором будет реализованно

- `build job`  соберет docker image c помощью kaniko из Dockerfile и запушит его в регистри, 
    job-а должна отрабатывать только в ветке develop
- `deploy job` - должна подключиться по ssh на server01, спулить проект и поднять контейнер со следующими параметрами
    
        - имя контейнера - node-env1
        - порт наружу 3000
        - ограничение по cup 1
        - ограничение по ram 1G

