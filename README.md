# deployment

**[English](#english) | [Русский](#русский)**

---

<a name="english"></a>
# English

CI/CD pipeline for automated application deployment using GitLab CI + Ansible.

Built from scratch for a production Node.js application with multiple environments.

## Stack

- **GitLab CI** — pipeline orchestration
- **Ansible** — deployment automation (roles, inventories, vault)
- **Docker / Docker Compose** — application runtime
- **Nginx** — reverse proxy with SSL (Let's Encrypt via Certbot)
- **Jinja2** — nginx and env config templating

## How it works

```
git push → GitLab CI → Ansible playbook → server
```

Pipeline clones this repo into the runner, sets up SSH, installs Ansible collections and runs the playbook for the target environment.

Deployment uses `deploy_helper` (Capistrano-style releases):

```
/app/
  releases/
    20240101120000/   ← previous release
    20240115143000/   ← new release
  current -> releases/20240115143000   ← symlink, switched atomically
  shared/
```

On finalize — symlink switches to new release, container restarts. Rollback = switch symlink back.

## Environments

| Branch pattern | Environment | Deploy trigger |
|---|---|---|
| `main` / `master` | production | manual |
| `test` | testing | manual |
| `*frontend*` | frontend | auto |
| any other | development | auto |

MR pipelines are disabled by default.

## Project structure

```
├── ci/
│   ├── app.yml                    # main pipeline entry point
│   └── templates/app/
│       ├── preflight.yml          # pre-deploy checks and fact output
│       ├── deployment.yml         # deployment stage
│       └── cleanup.yml            # old release cleanup
│
├── inventory/
│   ├── global/                    # shared vars for all environments
│   ├── development/               # dev hosts + vars
│   ├── testing/                   # test hosts + vars
│   ├── frontend/                  # frontend hosts + vars
│   └── production/                # prod hosts + vars (vault encrypted)
│
├── playbooks/
│   └── {environment}/
│       ├── deployment.yml
│       ├── cleanup.yml
│       └── factgen.yml
│
└── roles/
    ├── app-factgen/               # collect and display deployment facts
    ├── app-release/               # core deployment logic
    │   ├── tasks/
    │   │   ├── release_init.yml   # initialize deploy_helper
    │   │   ├── sync.yml           # rsync source code to new release path
    │   │   ├── hooks_after_sync.yml
    │   │   ├── env.yml            # generate .env from template
    │   │   ├── compose.yml        # update docker-compose stack
    │   │   ├── nginx.yml          # update nginx vhost config
    │   │   └── release_finalize.yml  # switch symlink, restart container
    │   └── templates/
    │       ├── app.env.j2         # .env template
    │       ├── nginx-app.conf.j2  # nginx config (HTTP + HTTPS)
    │       └── nginx-cloud.conf.j2
    ├── app-cleanup/               # remove old releases and stale nginx configs
    └── app-certbot/               # SSL certificate management
```

## Secrets

All sensitive variables (`secrets.yml` per environment) are encrypted with **Ansible Vault**. Vault password is passed via `$ANSIBLE_VAULT_PASSWORD` CI variable.

## Pipeline variables (GitLab CI)

| Variable | Description |
|---|---|
| `SSH_PRIVATE_KEY` | SSH key for connecting to target servers |
| `ANSIBLE_VAULT_PASSWORD` | Path to vault password file |
| `ENVIRONMENT` | Overrides auto-detected environment (optional) |

## Requirements

- GitLab Runner with Docker executor
- Ansible 2.13+
- Target servers: Linux, Docker, Docker Compose v2, Nginx

---

<a name="русский"></a>
# Русский

CI/CD пайплайн для автоматизированного деплоя приложения на базе GitLab CI + Ansible.

Написан с нуля для production Node.js приложения с поддержкой нескольких окружений.

## Стек

- **GitLab CI** — оркестрация пайплайна
- **Ansible** — автоматизация деплоя (роли, инвентари, vault)
- **Docker / Docker Compose** — запуск приложения
- **Nginx** — reverse proxy с SSL (Let's Encrypt через Certbot)
- **Jinja2** — шаблонизация конфигов nginx и .env

## Как работает

```
git push → GitLab CI → Ansible playbook → сервер
```

Пайплайн клонирует этот репозиторий в runner, настраивает SSH, устанавливает Ansible-коллекции и запускает плейбук для нужного окружения.

Деплой построен на `deploy_helper` (релизная схема в стиле Capistrano):

```
/app/
  releases/
    20240101120000/   ← предыдущий релиз
    20240115143000/   ← новый релиз
  current -> releases/20240115143000   ← симлинк, переключается атомарно
  shared/
```

При финализации симлинк переключается на новый релиз, контейнер перезапускается. Откат = переключить симлинк обратно.

## Окружения

| Паттерн ветки | Окружение | Запуск деплоя |
|---|---|---|
| `main` / `master` | production | вручную |
| `test` | testing | вручную |
| `*frontend*` | frontend | автоматически |
| любая другая | development | автоматически |

Запуск пайплайна для MR отключён по умолчанию.

## Структура проекта

```
├── ci/
│   ├── app.yml                    # точка входа пайплайна
│   └── templates/app/
│       ├── preflight.yml          # проверки перед деплоем, вывод фактов
│       ├── deployment.yml         # стадия деплоя
│       └── cleanup.yml            # очистка старых релизов
│
├── inventory/
│   ├── global/                    # общие переменные для всех окружений
│   ├── development/               # хосты и переменные dev
│   ├── testing/                   # хосты и переменные test
│   ├── frontend/                  # хосты и переменные frontend
│   └── production/                # хосты и переменные prod (зашифровано vault)
│
├── playbooks/
│   └── {environment}/
│       ├── deployment.yml
│       ├── cleanup.yml
│       └── factgen.yml
│
└── roles/
    ├── app-factgen/               # сбор и вывод фактов деплоя
    ├── app-release/               # основная логика деплоя
    │   ├── tasks/
    │   │   ├── release_init.yml   # инициализация deploy_helper
    │   │   ├── sync.yml           # rsync исходников в новый релиз
    │   │   ├── hooks_after_sync.yml
    │   │   ├── env.yml            # генерация .env из шаблона
    │   │   ├── compose.yml        # обновление docker-compose стека
    │   │   ├── nginx.yml          # обновление конфига nginx vhost
    │   │   └── release_finalize.yml  # переключение симлинка, перезапуск контейнера
    │   └── templates/
    │       ├── app.env.j2         # шаблон .env файла
    │       ├── nginx-app.conf.j2  # конфиг nginx (HTTP + HTTPS)
    │       └── nginx-cloud.conf.j2
    ├── app-cleanup/               # удаление старых релизов и конфигов nginx
    └── app-certbot/               # управление SSL-сертификатами
```

## Секреты

Все чувствительные переменные (`secrets.yml` для каждого окружения) зашифрованы через **Ansible Vault**. Пароль передаётся через CI-переменную `$ANSIBLE_VAULT_PASSWORD`.

## Переменные пайплайна (GitLab CI)

| Переменная | Описание |
|---|---|
| `SSH_PRIVATE_KEY` | SSH-ключ для подключения к целевым серверам |
| `ANSIBLE_VAULT_PASSWORD` | Путь к файлу с паролем vault |
| `ENVIRONMENT` | Переопределяет автоопределённое окружение (опционально) |

## Требования

- GitLab Runner с Docker executor
- Ansible 2.13+
- Целевые серверы: Linux, Docker, Docker Compose v2, Nginx
