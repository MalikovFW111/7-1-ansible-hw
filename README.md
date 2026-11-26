# Домашнее задание к занятию "`Название занятия`" - `Фамилия и имя студента`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

`Выполнены три плейбука: скачивание архива, установка tuned, изменение MOTD.`

```yaml
---
- name: Download and unpack archive
  hosts: localhost
  connection: local
  become: yes
  tasks:
    - name: Create directory for unpacking
      ansible.builtin.file:
        path: /opt/kafka
        state: directory
        mode: '0755'

    - name: Download Kafka archive
      ansible.builtin.get_url:
        url: https://archive.apache.org/dist/kafka/3.6.0/kafka_2.13-3.6.0.tgz
        dest: /tmp/kafka_2.13-3.6.0.tgz
        mode: '0644'

    - name: Unpack archive
      ansible.builtin.unarchive:
        src: /tmp/kafka_2.13-3.6.0.tgz
        dest: /opt/kafka
        remote_src: yes
        extra_opts: [--strip-components=1]
```
```
---
- name: Install and configure tuned
  hosts: localhost
  connection: local
  become: yes
  tasks:
    - name: Install tuned package
      ansible.builtin.apt:
        name: tuned
        state: present
        update_cache: yes

    - name: Start and enable tuned daemon
      ansible.builtin.systemd:
        name: tuned
        state: started
        enabled: yes
```
```yaml
---
- name: Install and configure tuned
  hosts: localhost
  connection: local
  become: yes
  tasks:
    - name: Install tuned package
      ansible.builtin.apt:
        name: tuned
        state: present
        update_cache: yes

    - name: Start and enable tuned daemon
      ansible.builtin.systemd:
        name: tuned
        state: started
        enabled: yes
```
```yaml
---
- name: Change system MOTD
  hosts: localhost
  connection: local
  become: yes
  vars:
    my_custom_motd: "Добро пожаловать! Система управляется с помощью Ansible."
  tasks:
    - name: Set custom MOTD
      ansible.builtin.copy:
        content: "{{ my_custom_motd }}\n"
        dest: /etc/motd
        mode: '0644'
```



---

### Задание 2

`Модифицирован плейбук из задания 1 (пункт 3) для использования динамических фактов`

```yaml
---
- name: Change MOTD with dynamic facts
  hosts: localhost
  connection: local
  become: yes
  tasks:
    - name: Set dynamic MOTD with IP, Hostname and greeting
      ansible.builtin.copy:
        content: |
          Hostname: {{ ansible_hostname }}
          IP Address: {{ ansible_default_ipv4.address }}
          
          Хорошего дня, системный администратор!
        dest: /etc/motd
        mode: '0644'
```



---

### Задание 3

`Создана роль apache_role для установки и настройки Apache с использованием Jinja2-шаблона и handler-ов.`
 
```yaml
---
- name: Install Apache web server
  ansible.builtin.apt:
    name: apache2
    state: present
    update_cache: yes

- name: Configure Apache ServerName (triggers handler on config change)
  ansible.builtin.lineinfile:
    path: /etc/apache2/apache2.conf
    regexp: '^#?ServerName'
    line: "ServerName {{ ansible_hostname }}"
    state: present
  notify: Restart Apache

- name: Deploy index.html from Jinja2 template
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: www-data
    group: www-data
    mode: '0644'

- name: Open port 80 in UFW
  community.general.ufw:
    rule: allow
    port: '80'
    proto: tcp

- name: Start and enable Apache service
  ansible.builtin.systemd:
    name: apache2
    state: started
    enabled: yes

- name: Check website availability
  ansible.builtin.uri:
    url: "http://{{ ansible_default_ipv4.address }}/"
    status_code: 200
  register: web_status
  retries: 3
  delay: 2
  until: web_status.status == 200
```