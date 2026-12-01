Role Name
=========

lighthouse-role

Requirements
------------

Ansible >= 2.16.3

Role Variables
--------------


|Переменная	|Значение по умолчанию	|Назначение|
| -------------- | ------------- | -----------------------------------|
|lighthouse_vcs	|"https://github.com/VKCOM/lighthouse.git"|	Ссылка на Git-репозиторий LightHouse, который модуль ansible.builtin.git клонирует на сервер.|
|lighthouse_location_dir	|"/var/www/lighthouse"|	Директория на сервере, в которую будут скачаны файлы статики LightHouse (index.html, app.js и др.) и откуда Nginx будет их отдавать.|
|lighthouse_access_log_name	|"lighthouse"|	Имя файла логов доступа Nginx (подставляется в шаблон конфига Nginx, например, /var/log/nginx/{{ lighthouse_access_log_name }}_access.log).|
|nginx_user_name	|"root"|	Имя системного пользователя, от имени которого будут запускаться рабочие процессы Nginx (директива user в nginx.conf).|


Dependencies
------------

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

```
---
- name: Install Lighthouse
  hosts: lighthouse
  pre_tasks:
    - name: Install dependencies for Lighthouse
      ansible.builtin.apt:
        name:
          - git
          - nginx
        state: present
      become: true
  roles:
    - lighthouse-role
```

License
-------

BSD

Author Information
------------------

An optional section for the role authors to include contact information, or a website (HTML is not allowed).
