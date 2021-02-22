## Общая информация

В программе есть несколько мест где поддерживаются скрипты. В каждом из мест используются разные аргументы. Но общий принцип почти везде одиннаковый:
* Бот
* Удаленное управление
* Кастомные метки
* Автономные скрипты

Для скриптов используется кодировка UTF-8 без BOM

## Шаблон для скриптов

Шаблон для отладки скриптов. Подойдет Visual Studio Community, Visual Studio Code, Xamarin Studio или другая среда разработки.
Так же учитывайте, что в программе доступны некоторые компоненты по умолчанию, например, Newtonsoft json, поэтому он может быть добавлен в скрипте, и будет доступен при вызове скрипта. Но для тестов, его следует добавить в проект.

Список пакетов и библиотек доступных в программе:
* CSScriptLibrary
* Discord
* HtmlAgilityPack
* iTunesLib
* KopiLua
* NAudio
* Newtonsoft.Json
* NLua
* OpenPop
* SocketIoClientDotNet
* SQLite-net
* SuperSocket
* TweetSharp
* websocket-sharp
* WebSocket4Net

## Дополнительные методы

Все данные методы сделаны, что бы упростить однотипные действия в скриптах:

Все методы доступны в модуле RutonyBotFunctions

`public static string GetScriptDirectory(string scriptname)`
Получение каталога в котором размещен скрипт из Мастерской. Может быть полезен, если в скрипте используется какая то база, которая идет в комплекте, что бы получить относительный путь к ней из каталога Workshop.

`public static bool FileHasString(string filename, string text)`
Проверка наличия строки в текстовом файле.

`public static void FileAddString(string filename, string text)`
Добавить строку в текстовый файл.

`public static void FileClear(string filename)`
Очистить текстовый файл.

`public static int FileLength(string filename)`
Количество строк в текстовом файле.

`public static string FileStringAt(string filename, int ind)`
Строка из текстовая файла под номер ind.

