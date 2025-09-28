# Примеры использования GitHub CLI

Этот файл содержит практические примеры команд GitHub CLI, которые были протестированы в ходе демонстрации.

## Основные команды

### Проверка аутентификации
```bash
gh auth status
```

### Список репозиториев
```bash
gh repo list --limit 10
```

### Поиск репозиториев
```bash
gh search repos --language=python --sort=stars --limit=5 "machine learning"
```

### Просмотр информации о репозитории
```bash
gh repo view scikit-learn/scikit-learn
```

### Клонирование репозитория
```bash
gh repo clone username/repository-name
```

## Работа с Issues и Pull Requests

### Поиск Issues
```bash
gh search issues --repo=microsoft/vscode --state=open --limit=3 "performance"
```

### Поиск Pull Requests
```bash
gh search prs --repo=facebook/react --state=open --limit=3 --sort=updated
```

## Работа с релизами
```bash
gh release list --repo=nodejs/node --limit=5
```

## API запросы

### Получение информации о пользователе
```bash
gh api user
```

### Статистика контрибьюторов
```bash
gh api repos/microsoft/vscode/stats/contributors --jq '.[0:3] | .[] | {author: .author.login, contributions: .total}'
```

### Информация об организации
```bash
gh api orgs/microsoft --jq '{name: .name, description: .description, public_repos: .public_repos, followers: .followers}'
```

## Создание нового репозитория
```bash
gh repo create my-new-repo --public --description "Описание репозитория"
```

## Работа с Gists
```bash
gh gist list --limit=5
gh gist create filename.txt --description "Описание gist"
```

Эти команды демонстрируют основные возможности GitHub CLI для автоматизации работы с GitHub.
