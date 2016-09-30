## Зависимости

Нужен `node` последней версии (я юзаю 5.9.1), `npm`, `mongodb` и `imagemagick`.

## О git-субмодулях

Субмодулей пока два: `node_modules/useless` и `node_modules/wyg`. Субмодули значительно осложняют жизнь, если коммиты идут как в host-проект, так и в его субмодули. Поэтому понадобился этот документ.

## Установка проекта

Клонируем репозиторий с ключом `--recursive` (это нужно для того, чтобы он подтянул субмодули).

```bash
git clone ssh://git@pk.kroitor.com/~/pk.git --recursive
```

Заходим в созданную папку, и делаем там:

```bash
npm install
```

Это подтянет зависимости, указанные в `package.json`, а также зависимости указанные в `package.json` субмодулей. Все эти зависимости упадут плоским списком в папку `node_modules`.

## Коммит в субмодуль

Допустим, вы поменяли что-то в подмодуле `useless`. Чтобы закоммитить изменения туда:

```bash
cd node_modules/useless
git commit -am "описание коммита"
git push
```

Если `git push` жалуется, что _you're not currently on a branch_ (что иногда случается по неизвестной причине), сделайте `git checkout master`, чтобы переключиться в основную ветку, и уже потом делайте коммит.

К сожалению, одним коммитом в репозиторий субмодуля дело не ограничится. Дело в том, что ссылка на субмодуль хранится в виде указателя на конкретный коммит, и если вы что-то наменяли в субмодуле, то ссылка поменялась, и нужно это изменение закоммитить. Выходим наверх в корень, и делаем коммит и пуш:

```bash
cd ../..
git commit -am "поменялся useless"
git push
```

## Обновление

Обычный `git pull` не обновляет субмодули — только ссылки на нужный коммит в них. Чтобы подтянуть изменения в субмодулях, надо делать `git submodule update`. И не забыть про возможные обновления в NPM модулях (скажем, добавили что-то в `package.json`). Полная процедура выглядит так:

```bash
git pull
git submodule update
npm install
npm update
```

Для удобства я залил скрипт `update.sh`, который делает это все. Поэтому достаточно просто запустить его для получения актуальной версии всего:

```bash
./update.sh
Already on 'master'
Your branch is up-to-date with 'origin/master'.
Already up-to-date.
```

В зависимости от состояния локального репозитория вывод скрипта `update.sh` может варьироваться.

## Скачивание свежей БД с сервера

Скачивание при наличии сертификатов выполняется скриптом `./db.sh` в корне папки с проектом (сертификаты установлены у всех разработчиков в команде):

```bash
mbp:pk igorkroitor$ ./db.sh 
Connected to pk.kroitor.com.
Fetching /usr/local/www/pk/president.database to president.database
/usr/local/www/pk/president.database                                                                                     100%   67MB   9.6MB/s   00:07    
mbp:pk igorkroitor$ 
```

Этот скрипт можно запускать в паре перед скриптом обновления дерева кода командой `./db.sh && ./update.sh` (выполняется из корневой папки проекта).

## Запуск в локальном терминале

Сначала надо запустить mongodb (он должен крутиться на локалхосте на 27017 порту). Для MacOS это делается ручным запуском демона `mongod` (ему надо указать папку с базами данных):

```bash
mongod --dbpath ~/pk/db
```

На FreeBSD он запускается как-то по-другому, и настраивается тоже. Вот тут есть мануал: [How to Install MongoDB on FreeBSD 10.1](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-freebsd-10-1)

Сервер запускается так:

```bash
node pk.js
```

В данный момент там валятся тесты (не работает БД), я пока еще выясняю причину, но HTTP должен завестись (правда ничего вразумительного отдаваться не будет).

Поскольку по умолчанию mongod запускается в foreground'е, специально для локального запуска в одном окне терминала был добавлен скрипт
```bash
~/pk/run-locally.sh
```
Этот скрипт останавливает процесс mongod, если он запущен, затем запускает mongod в background'е (по сути перезапускает mongod) и запускает node в foreground'е. Таким образом в терминале на переднем плане остаётся висеть процесс node и его output в консоль. Настройки для запуска mongod можно посмотреть в самом скрипте, лог mongod падает туда же, куда и db-файлы, в папку ~/pk/db.

## Troubleshooting локального запуска

Если запуск обламывается и node вываливается с такой ошибкой:
```
mbp:pk igorkroitor$ node pk.js

module.js:340
    throw err;
          ^
Error: Cannot find module 'underscore'
    at Function.Module._resolveFilename (module.js:338:15)
    at Function.Module._load (module.js:280:25)
    at Module.require (module.js:364:17)
    at require (module.js:380:17)
    at Object.<anonymous> (/Users/igorkroitor/pk/node_modules/useless/useless.js:15:9)
    at Module._compile (module.js:456:26)
    at Object.Module._extensions..js (module.js:474:10)
    at Module.load (module.js:356:32)
    at Function.Module._load (module.js:312:12)
    at Module.require (module.js:364:17)
```
Это значит, что надо выполнить установку зависимостей заново:
```bash
npm update && npm install
```

Если вываливается такая ошибка:
```
mbp:pk igorkroitor$ node pk.js

/Users/igorkroitor/pk/node_modules/useless/base/tier0/stdlib.js:75
                                                     for (var x of set) { out.
                                                                ^^
SyntaxError: Unexpected identifier
    at Module._compile (module.js:439:25)
    at Object.Module._extensions..js (module.js:474:10)
    at Module.load (module.js:356:32)
    at Function.Module._load (module.js:312:12)
    at Module.require (module.js:364:17)
    at require (module.js:380:17)
    at Object.<anonymous> (/Users/igorkroitor/pk/node_modules/useless/useless.js:56:5)
    at Module._compile (module.js:456:26)
    at Object.Module._extensions..js (module.js:474:10)
    at Module.load (module.js:356:32)

mbp:pk igorkroitor$ node --version
v0.10.32
```

Значит, надо скачать и установить последнюю версию node для разработчиков с [сайта nodejs.org](https://nodejs.org/) не ниже major version 6.

Если в процессе запуска node жалуется на то, что не может найти глобальные субмодули, типа, libiconv:
```/Users/igorkroitor/pk/node_modules/useless/base/uncaught.js:30
            throw e } }
            ^

Error: Cannot find module '../build/Debug/iconv.node' [re-thrown by a hook]
    at Function.Module._resolveFilename (module.js:440:15)
    at Function.Module._load (module.js:388:25)
    at Module.require (module.js:468:17)
    at require (internal/module.js:20:19)
    at Object.<anonymous> (/Users/igorkroitor/pk/node_modules/iconv/lib/iconv.js:29:14)
    at Module._compile (module.js:541:32)
    at Object.Module._extensions..js (module.js:550:10)
    at Module.load (module.js:458:32)
    at tryModuleLoad (module.js:417:12)
    at Function.Module._load (module.js:409:3)
```

Это значит, надо выполнить установку libiconv под node глобально с ключом -g:
```
sudo npm install iconv -g
```

## Запуск на удалённом сервере

Запуск, перезапуск и остановка node-сервера на удалённом хосте осуществляется с помощью `rc`-скриптов. Сначала запускается `mongod` (все команды выполняются от имени своего пользователя):

```bash
$ sudo /usr/local/etc/rc.d/mongod start
Starting mongod.
```

Перезапуск и остановка `mongod` осуществляются соответственно:

```bash
$ sudo /usr/local/etc/rc.d/mongod restart
Stopping mongod.
Waiting for PIDS: ...
Starting mongod.

$ sudo /usr/local/etc/rc.d/mongod stop
Stopping mongod.
Waiting for PIDS: ...
```

Перед самым первым запуском `mongod` необходимо добавить следующий параметр в файл `/etc/rc.conf`:

```bash
mongod_enable="YES"
```

В настоящий момент параметр `mongod_enable` уже установлен, а при его остутствии система сообщит об ошибке:

```bash
$ sudo /usr/local/etc/rc.d/mongod start
Cannot 'start' mongod. Set mongod_enable to YES in /etc/rc.conf or use 'onestart' instead of 'start'.
```

После запуска `mongod` запускаем `rc`-скрипт `pk`. Перед первичным запуском, необходимо указать имя файла приложения и рабочую директорию для `node`, добавив следующие параметры в файл `/etc/rc.conf`:

```bash
# PK node server setup
pk_enable="YES"
pk_folder="/usr/local/www/pk2"
pk_script="pk.js"
pk_user="www"
pk_group="www"
pk_output="/usr/local/www/pk2/pk.log"
```

Опциональный параметр `pk_output` специализирует файл вывода лога. Если он отсутствует, лог будет выводиться в файл `/usr/local/www/pk2/pk.log`.

В настоящий момент все необходимые настройки уже добавлены в `/etc/rc.conf`, поэтому сразу после запуска `mongod` переходим к запуску `pk`

Из соображений безопасности, node-сервер `pk` лучше запускать от имени своего пользователя (не `root`). В настоящий момент `pk` по умолчанию запускается от имени пользователя `www` в группе `www`.

Команды для запуска, перезапуска и остановки выглядят аналогично:

```bash
$ sudo /usr/local/etc/rc.d/pk start
Starting pk.

$ sudo /usr/local/etc/rc.d/pk restart
Stopping pk.
Waiting for PIDS: ....
Starting pk.

$ sudo /usr/local/etc/rc.d/pk stop
Stopping pk.
Waiting for PIDS: ....
```

Для того, чтобы остановить сервер, обновить репозиторий и затем заново перезапустить сервер предусмотрена команда `update`:

```bash
$ sudo /usr/local/etc/rc.d/pk update
Stopping pk.
Waiting for PIDS: ...
/usr/local/www/pk2
Already on 'master'
Your branch is up-to-date with 'origin/master'.
Already up-to-date.
Entering 'node_modules/as-table'
Entering 'node_modules/es7-object-polyfill'
Entering 'node_modules/string.ify'
Entering 'node_modules/useless'
Entering 'node_modules/wyg'
Starting pk.
```