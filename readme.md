# Домашняя работа по Ansible

Два хоста Debian, подключение по SSH под пользователем `ansible`.
В Debian пакет сетевых утилит называется `net-tools`.

## inventory

```ini
[servers]
node1
node2

[servers:vars]
ansible_user=ansible
ansible_python_interpreter=/usr/bin/python3
```

## homework.yaml

```yaml
---
- name: netology-ml
  hosts: servers
  gather_facts: false
  become: true

  vars:
    packages:
      - net-tools
      - git
      - tree
      - htop
      - mc
      - vim
    users:
      - devops_1
      - test_1

  tasks:
    - name: Проверить доступность хостов
      ansible.builtin.ping:
      become: false

    - name: Обновить список пакетов
      ansible.builtin.apt:
        update_cache: true

    - name: Установить пакеты
      ansible.builtin.apt:
        name: "{{ packages }}"
        state: present

    - name: Скопировать test.txt
      ansible.builtin.copy:
        src: test.txt
        dest: /tmp/test.txt
        mode: "0644"

    - name: Создать группы
      ansible.builtin.group:
        name: "{{ item }}"
        state: present
      loop: "{{ users }}"

    - name: Создать пользователей и домашние каталоги
      ansible.builtin.user:
        name: "{{ item }}"
        group: "{{ item }}"
        home: "/home/{{ item }}"
        create_home: true
        state: present
      loop: "{{ users }}"
```

## Запуск

```bash
ansible-playbook -i inventory homework.yaml
```

## Лог выполнения

```text

PLAY [netology-ml] *************************************************************

TASK [Проверить доступность хостов] ********************************************
ok: [node2]
ok: [node1]

TASK [Обновить список пакетов] *************************************************
changed: [node1]
changed: [node2]

TASK [Установить пакеты] *******************************************************
changed: [node1]
changed: [node2]

TASK [Скопировать test.txt] ****************************************************
changed: [node2]
changed: [node1]

TASK [Создать группы] **********************************************************
changed: [node2] => (item=devops_1)
changed: [node1] => (item=devops_1)
changed: [node2] => (item=test_1)
changed: [node1] => (item=test_1)

TASK [Создать пользователей и домашние каталоги] *******************************
changed: [node2] => (item=devops_1)
changed: [node1] => (item=devops_1)
changed: [node2] => (item=test_1)
changed: [node1] => (item=test_1)

PLAY RECAP *********************************************************************
node1                      : ok=6    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
node2                      : ok=6    changed=5    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```
