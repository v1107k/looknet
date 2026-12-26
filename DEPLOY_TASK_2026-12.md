# Задача: выкатить на прод всё, что влито в main (LookNet, декабрь 2026)

Ты — Claude Code на компьютере владельца, у которого есть SSH-доступ к продакшен-серверу LookNet.
Всё уже влито в `main` на GitHub. Нужно, чтобы это заработало на www.looknet.com и api.looknet.com.
Работай сам, без лишних вопросов. Останавливайся и спрашивай владельца **только** в местах, помеченных «СТОП».

## Что уже известно

- Репозитории: `v1107k/looknet-front` (Nuxt 2) и `v1107k/looknet-backend` (Laravel 11, PHP 8.4).
- **Фронт уже на проде.** Его деплоит GitHub Actions (`.github/workflows/deploy-front.yml`) на каждый push в main,
  через `/usr/local/sbin/looknet-front-deploy`. Последний деплой прошёл успешно: `/es` отвечает 200,
  в HTML есть `type="module"`. Нужно только сверить, что задеплоен последний коммит main.
- **Бэкенд НЕ задеплоен.** На проде стоит версия примерно от 2026-11-17 (`44272073`). В main с тех пор
  влиты PR #116–#123 (последний коммит — merge PR #123, `0c46ae7`, или новее). Автодеплой бэкенда
  (`production-deploy.yml`: scp в `/home/apps/backend` + `sudo /home/apps/.deploy.sh backend`) в GitHub не запускался.
- Фронтенд-сервер: `<PROD_SERVER_IP>` (возьми из локального SSH-конфига владельца), приложение в `/home/apps/frontend`, PM2 `frontend`, порт 3256.
  Бэкенд обычно в `/home/apps/backend`. Проверь сам: может быть на том же сервере или на другом.
- Изображения лежат в S3 (`mpny-client`, us-east-2). Сейчас S3 отвечает `403 AllAccessDisabled`, AWS ещё
  восстанавливает аккаунт после оплаты. Это не ошибка деплоя.

## Правила

- Секреты (`.env`, ключи) никогда не печатай целиком. Показывай только имя переменной и первые 3–5 символов значения.
- Тестовых данных на проде не создавай. Тестовые запросы — только GET.
- Перед изменениями в БД сделай бэкап. Перед правкой `.env` сохрани его копию.
- Если команда упала — не продолжай вслепую: разберись, почини или откати, а потом иди дальше.
- В конце дай владельцу короткий отчёт на русском: что сделано, что проверено, что осталось.

## Шаг 1. Разведка (только чтение)

1. Зайди на сервер, найди каталог бэкенда (`/home/apps/backend`?) и посмотри, как он деплоится:
   `cat /home/apps/.deploy.sh`, `git -C /home/apps/backend log -1` (если это git-клон), владелец файлов, PHP (`php -v`).
2. Как запущены очередь и планировщик: `supervisorctl status` / `pm2 ls` / `systemctl list-units | grep -i -E "queue|horizon|worker"`,
   `crontab -l` (и у пользователя, от которого крутится приложение) — там должен быть `php artisan schedule:run`.
3. `php artisan migrate:status | tail -20` — какие миграции не выполнены (ожидаются `2026_11_02…` и новее, до `2026_12_20_000100`).
4. Сверь фронт: последний коммит `main` на GitHub против запущенного (`/var/log/looknet-deploy/front.log`,
   `curl -s https://www.looknet.com/_nuxt/build-id.json`).

## Шаг 2. Бэкап

1. Бэкап БД (параметры возьми из `.env` бэкенда, не печатая пароль):
   `mysqldump --single-transaction --quick --routines <db> | gzip > /root/backup-looknet-$(date -u +%Y%m%dT%H%M%SZ).sql.gz`
   Проверь размер файла (не ноль).
2. `cp -p /home/apps/backend/.env /root/backend.env.$(date -u +%Y%m%dT%H%M%SZ)`.
3. Если бэкенд не git-клон — заархивируй текущий код: `tar czf /root/backend-code-<дата>.tgz --exclude=vendor --exclude=storage /home/apps/backend`.

## Шаг 3. `.env` бэкенда (Stripe, важно)

PR #116 исправил чтение ключей Stripe и включил проверку подписи вебхуков. Перед деплоем приведи `.env` к виду:

- `STRIPE_API_KEY` — секретный ключ `sk_live_...`. Раньше он лежал в `STRIPE_WEBHOOK_SECRET`. Если там `sk_...`,
  скопируй это значение в `STRIPE_API_KEY`; если `STRIPE_API_KEY` пуст, код и так возьмёт его оттуда.
- `STRIPE_WEBHOOK_SIGNING_SECRET` — секрет подписи вебхука `whsec_...` (код также читает старое `WEBHOOK_CLIENT_SECRET`).
  Проверь, что одно из них непустое и начинается с `whsec_`.
  **СТОП**, если `whsec_` нигде нет: попроси владельца взять его в Stripe Dashboard → Developers → Webhooks →
  эндпоинт `https://api.looknet.com/...` → Signing secret. Без него после деплоя Stripe-вебхуки будут отклоняться
  (Stripe повторяет их 3 дня, так что до получения ключа ничего не теряется).
- `STRIPE_SIGNATURE_VERIFY=true` (это значение по умолчанию).
- Для перевода контента нужен `OPENAI_KEY`: проверь, что он есть. Он уже используется для AI-описаний.
  Необязательные: `CONTENT_TRANSLATE_MODEL` (`gpt-4o-mini`), `CONTENT_AUTO_TRANSLATE=false` (выключено по умолчанию после `I18N-COST-1`, не включать без лимитов).
- `CORS_ALLOWED_ORIGINS` (после влития hardening PR): по умолчанию разрешены `https://www.looknet.com`, `https://looknet.com`, `https://admin.looknet.com`, `https://localhost`, `capacitor://localhost`. Добавь сюда staging/preview-домены, если нужны.
- **Порядок выката OAuth (hardening PR):** сначала выкати `looknet-backend` (добавляет `/api/auth/oauth/exchange` и `/api/auth/oauth/link-code`), затем `looknet-front`.

## Шаг 4. Выкатить код бэкенда

Сделай так же, как это делает `.deploy.sh`, но с текущим `main`:
- если `/home/apps/backend` — git-клон: `git fetch origin && git checkout main && git pull --ff-only origin main`;
- если нет: возьми `main` с GitHub (`git clone --depth 1` во временную папку) и разложи поверх, не трогая `.env`,
  `storage/` и `vendor/` (rsync с этими исключениями), либо запусти `sudo /home/apps/.deploy.sh backend`,
  если он делает именно это.

Дальше, в каталоге бэкенда от пользователя приложения:

```bash
composer install --no-dev --optimize-autoloader --no-interaction
php artisan down --retry=30          # если сайт должен быть доступен — пропусти, миграции короткие
php artisan migrate --force
php artisan config:cache && php artisan route:cache && php artisan view:cache
php artisan responsecache:clear
php artisan up
php artisan queue:restart            # и/или supervisorctl restart <воркеры> / horizon:terminate
```

Если `.deploy.sh` перезапускает php-fpm, сделай то же: `systemctl reload php8.4-fpm` или соответствующую версию.

## Шаг 5. Данные (одноразовые команды)

```bash
# 1) мусорные категории: сначала посмотреть, потом удалить (мягко, обратимо: --restore)
php artisan categories:cleanup-junk
php artisan categories:cleanup-junk --apply

# 2) испанская версия контента из админки (CMS-страницы, категории, фильтры, FAQ, SEO, блог…)
php artisan i18n:translate-content --dry-run      # покажет объём
php artisan i18n:translate-content                # переводит через OpenAI; может идти долго — запускай в screen/tmux

# 3) карта сайта
php artisan sitemap:generate
php artisan responsecache:clear
```

Ожидается: cleanup найдёт около 34 категорий (`cat`, `lvl-4`, `lvl-4-2`, `formal`, `lounge`, `party-2`…).
Категории, в которых есть объявления, команда не удаляет, а только перечисляет — внеси их в отчёт.

## Шаг 6. Фронт

1. Если на шаге 1 задеплоенный фронт не совпал с последним `main`, запусти деплой вручную от root:
   `/usr/local/sbin/looknet-front-deploy deploy <sha последнего main>` и смотри `/var/log/looknet-deploy/front.log`.
   Сборка теперь идёт примерно вдвое дольше: собираются modern- и legacy-бандлы.
2. Кэш страниц для гостей в nginx (ускоряет отдачу HTML). Файл `deploy/server/looknet-front-microcache.conf`
   лежит в репозитории фронта, инструкция внутри. Установи по ней:
   - положи файл в `/etc/nginx/conf.d/`;
   - создай `/var/cache/nginx/looknet`;
   - добавь строки «SITE» в `location /` (и в location страниц объявлений) файла `/etc/nginx/sites-enabled/frontend`;
   - затем `nginx -t && systemctl reload nginx`.
   Проверь:
   - `curl -sI https://www.looknet.com/ | grep -i x-cache`: сначала MISS, на втором запросе HIT;
   - с cookie вошедшего пользователя (`-H 'Cookie: auth.loggedIn=true'`) должно быть BYPASS;
   - `/settings` никогда не HIT.
   Если что-то не так — откати по инструкции из файла.

## Шаг 7. Проверка (всё — GET-запросами)

- `curl -s "https://api.looknet.com/api/text-pages?page_key=home" | grep -o '"content_locale":"[a-z]*"'` выводит `content_locale`.
- `curl -s -H "Accept-Language: es" "https://api.looknet.com/api/categories?search=status:1,0;parent_category:0&lean=1"` —
  названия по-испански и без ошибок: «Vehículos», «Empleos», «Electrónica», «Niños y bebés».
- Тот же запрос с `Accept-Language: en` возвращает английские названия: кэш теперь раздельный по языкам.
- `curl -s "https://api.looknet.com/api/categories/cat"` → 404.
- https://www.looknet.com/es и https://www.looknet.com/es/catalog открываются на испанском (200), а /catalog — на английском.
- https://www.looknet.com/sitemap.xml → 200, у `lastmod` сегодняшняя дата.
- `tail -n 100 storage/logs/laravel-*.log` (или `laravel.log`) — нет новых ошибок после деплоя.
- Воркеры очереди работают, в cron есть `schedule:run`.
- Stripe: в Dashboard → Webhooks последние события после деплоя доставлены (200), а не 400 из-за подписи.
- S3: `curl -sI https://mpny-client.s3.us-east-2.amazonaws.com/` — пока `403 AllAccessDisabled`, AWS не восстановлен;
  после восстановления картинки на сайте появятся сами, без деплоя.

## Шаг 8. Отчёт владельцу (на русском)

Коротко:
- какой коммит бэкенда и фронта теперь на проде;
- какие миграции прошли;
- сколько категорий удалено и какие оставлены из-за объявлений;
- сколько записей переведено на испанский;
- статус Stripe-ключей и микрокэша nginx;
- статус S3;
- найденные проблемы и что с ними сделано;
- где лежат бэкапы.

## Откат, если что-то пошло не так

- Код бэкенда: вернуть предыдущую версию (git checkout предыдущего коммита или распаковать архив из шага 2),
  затем `composer install --no-dev`, `php artisan config:cache`, `php artisan queue:restart`.
- Удалённые категории: `php artisan categories:cleanup-junk --restore`.
- БД целиком: восстановить из `/root/backup-looknet-*.sql.gz` — только если иначе нельзя, и только после **СТОП** и вопроса владельцу.
- `.env`: вернуть копию из `/root/backend.env.*`, затем `php artisan config:cache`.
- Фронт: `looknet-front-deploy` сам откатывается при неудачной проверке. Микрокэш откатывается удалением
  строк «SITE» и `systemctl reload nginx`.
