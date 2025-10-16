## Структура проекта

Dockerfile
docker-compose.yml
inventory.ini
playbook.yml
group_vars/all.yml
roles/
packages/
users/
zsh/
ssh/
nginx/
deploy_static/
files/static.zip
README.md

## Как запускать

1. Кидаем архив статики в `files/static.zip`
2. Поднимаем контейнер:

docker compose up --build -d

Запускаем Ansible:

ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory.ini playbook.yml --ask-pass

Пароль root: root

Проверяем статику в браузере:

http://localhost:8080/images/

SSH 

ssh deploy@127.0.0.1 -p 2222
root

