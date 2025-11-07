# MGG - My Git Guide

### Настройка Git

```bash
# Показать глобальные настройки
git config --global --list

# Показать все настройки (глобальные + локальные)
git config --list

# Установить имя пользователя
git config --global user.name "ваше_имя"

# Установить email пользователя
git config --global user.email "ваш@email.com"
```

### Работа с репозиториями

```bash
# Создать новый репозиторий в текущей папке
git init

# Склонировать существующий репозиторий
git clone [url-репозитория]

# Показать статус файлов
git status

# Добавить файл в отслеживание
git add [имя_файла]

# Добавить все файлы
git add .

# Создать коммит с сообщением
git commit -m "описание изменений"

# Переименовать ветку в main
git branch -M main

# Добавить удаленный репозиторий
git remote add origin [url-репозитория]

# Показать привязанные репозитории
git remote -v
```

### Работа с ветками

```bash
# Показать все ветки
git branch

# Создать новую ветку
git branch [имя_ветки]

# Переключиться на ветку
git checkout [имя_ветки]

# Переключиться на коммит по хешу
git checkout [хеш_коммита]
```

### Загрузка и выгрузка изменений

```bash
# Загрузить изменения с удаленного репозитория
git pull origin main

# Выгрузить изменения в удаленный репозиторий
git push origin main

# Первая выгрузка с установкой отслеживания
git push -u origin main

# Выгрузить конкретную ветку
git push origin [имя_ветки]
```

### Слияние веток

```bash
# Классическое слияние (merge)
git checkout main
git merge feature-branch

# Перебазирование (rebase)
git checkout main
git rebase feature-branch
```

### Управление файлами

```bash
# Удалить файл из репозитория
git rm [имя_файла]
```

### Настройка SSH для GitHub

```bash
# Перейти в домашнюю директорию
cd ~

# Посмотреть SSH ключи
ls -la .ssh/

# Сгенерировать новый SSH ключ
ssh-keygen -t ed25519 -C "ваш@email.com"

# Скопировать публичный ключ в буфер обмена
clip < ~/.ssh/id_ed25519.pub

# Проверить подключение к GitHub
ssh -T git@github.com
```

### Сохранение учетных данных

```bash
# Сохранить логин и пароль (осторожно!)
git config --global credential.helper store
```

---

*Для работы с GitHub добавьте SSH ключ в настройках аккаунта на github.com*

---
# Стили оформления
## Корпоративный

```bash
git commit -m "LGS-239: Дополнить список пасхалок новыми числами"
```

## Conventional Commits

```bash
# feat — для новой функциональности
# fix — для исправленных ошибок
git commit -m "feat: добавить подсчёт суммы заказов за неделю"
```

## GitHub-стиль

```bash
git commit -m "Исправить #334, добавить график температуры"
```
