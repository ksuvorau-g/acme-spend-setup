# Как развернуть свою копию на GitHub

В итоге у вас будет свой репозиторий с CI, защищённой веткой `main`, тегом `baseline` и доступом для Claude Code.

В командах замените `<логин>` на свой логин или имя организации, а `<репозиторий>` на имя своей копии.

## 1. Выберите, где будет копия

| Вариант | Защита `main` | Кто видит |
|---|---|---|
| Публичный репозиторий | Работает на бесплатном тарифе | Все, включая ваши PR с решениями |
| Приватный в личном аккаунте | Нужен GitHub Pro | Только приглашённые |
| Приватный в организации | Нужен тариф Team или Enterprise | Те, кому организация дала доступ |

## 2. Создайте репозиторий

Создайте на GitHub **пустой** репозиторий: без README, `.gitignore` и лицензии.

Кнопка Fork не подходит: форк публичного репозитория нельзя сделать приватным, а PR по умолчанию открываются в исходный проект.

Скопируйте туда проект:

```
git clone https://github.com/ksuvorau-g/acme-spend-app.git <репозиторий>
cd <репозиторий>
git remote set-url origin git@github.com:<логин>/<репозиторий>.git
git push -u origin main
git push origin baseline
```

Если SSH-ключ на GitHub не настроен, используйте адрес `https://github.com/<логин>/<репозиторий>.git`.

**Проверьте:** на GitHub видны ветка `main` и тег `baseline`.

## 3. Дождитесь первого CI

CI запустится сам после push. На вкладке Actions должны пройти две проверки:

- `Build, lint, types, tests`
- `Docker images, Playwright`

Правила из следующего шага настраивайте после этого: до первого запуска GitHub не предлагает эти проверки в поиске.

## 4. Создайте правила

Settings → Rules → Rulesets → New ruleset. Нужны два правила. Classic branch protection дополнительно не создавайте.

### Ветка `main`: New branch ruleset

| Настройка | Значение |
|---|---|
| Ruleset name | `main` |
| Enforcement status | `Active` |
| Bypass list | Пустой |
| Target branches | Include default branch |
| Restrict deletions | Включить |
| Block force pushes | Включить |
| Require a pull request before merging | Включить |
| Required approvals | `0`, если вы один. `1`, если есть второй человек |
| Дополнительный approve для unattributed changes | Выключить |
| Require status checks to pass | Включить и добавить обе проверки из шага 3 |

Свой PR одобрить нельзя. Если вы один и поставите `1`, мержить PR не получится.

Опция про unattributed changes находится внутри правила о PR и может быть включена по умолчанию. Она требует ещё один approve, если GitHub не узнал автора коммита.

### Тег `baseline`: New tag ruleset

| Настройка | Значение |
|---|---|
| Ruleset name | `baseline` |
| Enforcement status | `Active` |
| Bypass list | Пустой |
| Target tags | Include by pattern: `baseline` |
| Restrict updates | Включить |
| Restrict deletions | Включить |

### Проверьте правила

```
git switch main
git commit --allow-empty -m "Check protection"
git push
```

GitHub должен отклонить push. Затем уберите этот коммит:

```
git reset --hard origin/main
```

## 5. Пригласите команду

Этот шаг нужен, только если вы работаете в одной копии. Для сравнения разных workflow лучше отдельная копия на каждый.

- **Личный аккаунт:** Settings → Collaborators → Add people.
- **Организация:** Settings → Collaborators and teams, роль Write.

Когда есть второй человек, поставьте в правиле `main` **Required approvals** = `1`.

По желанию можно требовать отдельного ревью для банковской части. Добавьте через PR файл `.github/CODEOWNERS` и включите в правиле `main` опцию **Require review from Code Owners**:

```
/apps/api/src/banking/ @<логин-ревьюера>
```

У владельца кода должно быть право записи в репозиторий. Свои PR он одобрить не сможет, для них нужен второй владелец.

## 6. Выпустите токен для Claude Code

Токен нужен серверу GitHub MCP, чтобы агент мог читать и создавать PR и задачи. Команды `git push` и `git pull` его не используют, они работают через ваш SSH-ключ или вход в GitHub.

Токен у каждого свой. Какой именно, зависит от вашей роли:

| Кто вы | Тип токена | Права |
|---|---|---|
| Владелец копии | Fine-grained | См. ниже |
| Участник организации, которой принадлежит копия | Fine-grained, Resource owner: организация | См. ниже |
| Приглашены в чужой публичный репозиторий | Classic | `public_repo` |
| Приглашены в чужой приватный репозиторий | Classic | `repo` |

Fine-grained токены пока не работают для тех, кого пригласили в чужой репозиторий. Classic токен действует на все репозитории, к которым у вас есть доступ, поэтому ставьте короткий срок. В организации токен может потребовать одобрения администратора или входа через SSO.

### Fine-grained токен

Аватар → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token:

| Поле | Значение |
|---|---|
| Token name | `acme-spend-mcp` |
| Expiration | 30 дней или меньше |
| Resource owner | Владелец копии: вы или организация |
| Repository access | Only select repositories, только ваша копия |
| Contents | Read and write |
| Issues | Read and write |
| Pull requests | Read and write |

Metadata: Read-only добавится сама. Другие права не нужны.

Токен показывается один раз. Не храните его в репозитории и не вставляйте в чаты. Если он куда-то попал, сразу отзовите его на той же странице.

## 7. Подключите Claude Code

Задайте токен в том же терминале, где запускаете Claude Code, и запускайте его в папке проекта.

PowerShell:

```
$env:GITHUB_MCP_TOKEN = "<токен>"
claude
```

bash или zsh:

```
export GITHUB_MCP_TOKEN=<токен>
claude
```

Переменная живёт, пока открыт терминал. В новом окне её нужно задать снова.

При первом запуске одобрите сервер `github`, затем наберите `/mcp`: сервер должен быть подключён. Попросите агента показать последние PR в вашем репозитории.

## Проверка готовности

- [ ] На GitHub есть ветка `main` и тег `baseline`
- [ ] Обе проверки CI зелёные
- [ ] Прямой push в `main` отклоняется
- [ ] `docker compose up --build` запускает приложение на http://localhost:8080
- [ ] В Claude Code сервер `github` подключён
- [ ] Папка проекта лежит отдельно от `acme-spend-setup`

## Если что-то не работает

| Что видно | Что проверить |
|---|---|
| Проверок CI нет в поиске при настройке правила | CI ещё не запускался. Дождитесь первого запуска |
| Прямой push в `main` проходит | Статус правила `Active`, Bypass list пустой. Для приватного репозитория проверьте тариф |
| PR не мержится, хотя CI зелёный | **Required approvals** и опцию про unattributed changes |
| `github` в `/mcp` не подключён | Токен задан в этом же терминале и не истёк. Перезапустите `claude` |
| MCP подключён, но агент не может создать PR | Права токена и выбранный репозиторий. Приглашённым нужен classic токен |
| `docker` не найден в PowerShell | Если Docker стоит в WSL, добавляйте `wsl`: `wsl docker compose up --build` |
| Порт занят | Скопируйте `.env.example` в `.env` и поменяйте порт |
