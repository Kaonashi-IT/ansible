# Ansible Nginx site

Плейбук создаёт каталог сайта, HTML-страницу и конфиг Nginx.
Параметры задаются переменными `app_name`, `root_dir`, `nginx_port`.

## Проверка синтаксиса

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check

