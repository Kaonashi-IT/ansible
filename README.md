# Настраиваемый сайт Nginx через Ansible

Учебный проект: один Ansible-плейбук создаёт каталог сайта, HTML-страницу и конфигурацию виртуального хоста Nginx. Все параметры задаются переменными `app_name`, `root_dir` и `nginx_port`.

## Состав проекта

- `inventory.ini` — описание целевого хоста.
- `site.yml` — основной плейбук.
- `templates/index.html.j2` — шаблон HTML-страницы.
- `templates/nginx-site.conf.j2` — шаблон конфигурации Nginx.
- `README.md` — описание запуска и проверки.

## Переменные

В `site.yml` объявлены:

- `app_name` — название сайта, подставляется в HTML и комментарий конфига.
- `root_dir` — каталог сайта, создаётся до записи страницы.
- `nginx_port` — порт, который слушает Nginx.

## Подготовка

Ansible устанавливается на управляющую машину:

```bash```
sudo apt update
sudo apt install -y ansible nginx


Проверка и запуск
Проверка синтаксиса:

```bash```
ansible-playbook -i inventory.ini site.yml --syntax-check
Просмотр предполагаемых изменений:

```bash```
ansible-playbook -i inventory.ini site.yml --check --diff
Применение плейбука:

```bash```
ansible-playbook -i inventory.ini site.yml -K
