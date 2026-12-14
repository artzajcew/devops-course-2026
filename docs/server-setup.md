# Настройка учебного сервера

## 10. Ansible

Проект размещается в ~/devops-course-2026/ansible в файловой системе WSL.
Управляющий узел подключается по SSH к Ubuntu Server 24.04 amd64 на devops-vm.
Перед запуском сверьте Host-only IP в обоих inventory с выводом ip -brief address
на VM. Проверьте отпечаток ключа хоста по консоли VM и выполните первый вход
student по порту 22. Не используйте NAT 2222 или отключение проверки ключа.

В WSL нужны ansible-core >= 2.16, sshpass и ключ ~/.ssh/devops_vm с правами 0600
и соответствующий открытый ключ .pub. Ключ с парольной фразой загрузите в агент.
Пароли вводятся только в интерактивные запросы SSH и sudo.

```bash
cd ~/devops-course-2026/ansible
ansible-galaxy collection install -r requirements.yml
ansible-inventory -i inventory/bootstrap.ini --graph
ansible-inventory --graph
ansible-playbook -i inventory/bootstrap.ini site.yml --syntax-check
ansible-playbook site.yml --syntax-check
ansible-playbook verify.yml --syntax-check
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
```

Первый запуск использует student из inventory/bootstrap.ini. Роль base проверяет ОС,
устанавливает python3-requests, Docker Engine из официального репозитория и запускает службу.
Роль ssh создаёт devops и настраивает sudo без пароля. До отключения входа по паролю
отдельный SSH-процесс из WSL проверяет ключ и sudo -n. Ошибка останавливает запуск
до изменения sshd. Правила UFW разрешают входящие TCP 22 и 80. Членство в docker
и NOPASSWD дают административный доступ, ключ следует защищать соответствующим образом.

Роль nginx отключает default site и направляет HTTP с порта 80 на 127.0.0.1:5000.
Роль app сначала загружает ghcr.io/artzajcew/devops-ci-app:742924b8ba0d4ac1a576a9d8daad721c7e87b25d,
затем запускает devops-ci-app с привязкой 127.0.0.1:5000 к 5000/tcp в контейнере.
Версию задаёт app_tag в group_vars/all.yml. Проверка /health ожидает HTTP 200 и status=ok.

Для повторного запуска используется inventory/prod.ini, пользователь devops и ключ.
Команды из каталога ansible:

```bash
ansible all -m ping
ansible-playbook site.yml
ansible-playbook verify.yml
ansible-playbook verify.yml
curl --fail http://192.168.56.101/health
curl --fail http://192.168.56.101/
```

При неизменной конфигурации ожидаются changed=0 и failed=0.
Аудит только читает конфигурацию SSH, сведения о контейнере и HTTP-ответ.
Для восстановления примените site.yml, затем снова запустите verify.yml.
