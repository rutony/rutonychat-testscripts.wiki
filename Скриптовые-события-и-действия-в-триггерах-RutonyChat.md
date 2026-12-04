Автономные C#-скрипты могут расширять редактор триггеров: добавлять собственные события и действия, описывать их параметры и передавать данные для условий и подстановок.

Например, скрипт может получать события от игры или внешнего сервиса, а пользователь — выбирать их в редакторе и связывать с обычными действиями RutonyChat. Самому скрипту не обязательно отправлять сообщения, запускать оповещения или решать, какой триггер нужно выполнить: это настраивается в интерфейсе.

Для этого скрипт реализует интерфейс `ITriggerExtension` из пространства имён `RutonyChat.Scripting`. Можно добавить только события, только действия или обе возможности сразу. Обычные автономные скрипты продолжают работать через существующие обработчики.

## Как подключить расширение

1. Сохраните код скрипта в файл с расширением `.cs`, в кодировке UTF-8 без BOM.
2. Поместите файл в каталог скриптов RutonyChat.
3. Откройте **«Автономные скрипты»**, добавьте файл и задайте имя пресета.
4. Включите скрипт. Если он использует сообщения чата или штатные события, включите соответствующие флаги их приёма.
5. Сохраните настройки и нажмите штатную кнопку обновления/перезапуска автономных скриптов.

После успешной загрузки новые элементы появятся в деревьях редактора:

```text
События                              Действия
└─ Скрипты                           └─ Скрипты
   └─ Имя автономного скрипта            └─ Имя автономного скрипта
      └─ Название события                  └─ Название действия
```

При следующем запуске программы включённый автономный скрипт загружается автоматически. Выбирать файл скрипта заново в каждом триггере не требуется.

Настройки подключения самого расширения задаются через параметры автономного скрипта. Параметры отдельного действия — в его карточке внутри триггера. Например, адрес устройства можно настроить у скрипта, а цвет и яркость — отдельно в каждом действии.

## Пример: своё событие из чата и обработка текста

Пример ниже добавляет:

- событие **«Сообщение примера»** — публикуется по команде `!extension`;
- поля события **«Текст»**, **«Длина текста»** и **«Есть текст»**;
- действие **«Оформить текст»** — добавляет префикс и при необходимости переводит текст в верхний регистр;
- результат действия **«Готовый текст»** — его можно вставить в следующий ответ бота.

Такой сценарий можно собрать и штатными средствами. Здесь команда используется как простой способ показать весь путь расширения, без подключения к внешнему API.

Сохраните код в файл `TriggerExtensionExample.cs`:

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;
using RutonyChat.Scripting;

namespace RutonyChat {
    public sealed class Script : ITriggerExtension {
        private ITriggerExtensionContext extension;
        private string command = "!extension";
        public void InitParams(string parameters) {
            if (!string.IsNullOrWhiteSpace(parameters)) command = parameters.Trim();
        }
        public void Register(ITriggerExtensionContext context) {
            extension = context;
            context.RegisterEvent(new ScriptEventDescriptor {
                Id = "message", Name = "Сообщение примера", Description = "Команда !extension с текстом из любого подключённого чата",
                Names = new Dictionary<string, string> { { "en", "Example message" } },
                Fields = new[] {
                    new ScriptField("text", "Текст", ScriptFieldType.Text) { Names = new Dictionary<string, string> { { "en", "Text" } } },
                    new ScriptField("length", "Длина текста", ScriptFieldType.Number) { Names = new Dictionary<string, string> { { "en", "Text length" } } },
                    new ScriptField("hasText", "Есть текст", ScriptFieldType.Boolean) { Names = new Dictionary<string, string> { { "en", "Has text" } } }
                }
            });
            context.RegisterAction(new ScriptActionDescriptor {
                Id = "decorate", Name = "Оформить текст", Description = "Добавить префикс и при необходимости изменить регистр",
                Names = new Dictionary<string, string> { { "en", "Decorate text" } },
                Parameters = new[] {
                    new ScriptField("text", "Текст", ScriptFieldType.Text) { Names = new Dictionary<string, string> { { "en", "Text" } } },
                    new ScriptField("prefix", "Префикс", ScriptFieldType.Text) { DefaultValue = "Результат: ", Names = new Dictionary<string, string> { { "en", "Prefix" } } },
                    new ScriptField("uppercase", "Заглавные буквы", ScriptFieldType.Boolean) { DefaultValue = true, Names = new Dictionary<string, string> { { "en", "Uppercase" } } }
                },
                Results = new[] { new ScriptField("result", "Готовый текст", ScriptFieldType.Text) { Names = new Dictionary<string, string> { { "en", "Formatted text" } } } }
            }, DecorateAsync);
        }
        private Task DecorateAsync(IScriptActionContext action, CancellationToken cancellationToken) {
            cancellationToken.ThrowIfCancellationRequested();
            string text = action.Parameters.GetString("text");
            if (action.Parameters.GetBoolean("uppercase")) text = text.ToUpperInvariant();
            action.SetResult("result", action.Parameters.GetString("prefix") + text);
            action.Log("Text formatted");
            return Task.CompletedTask;
        }
        public void NewMessageEx(string site, string name, string text, bool system, Dictionary<string, string> parameters) {
            if (system || text == null) return;
            if (text != command && !text.StartsWith(command + " ", StringComparison.OrdinalIgnoreCase)) return;
            string input = text.Length > command.Length ? text.Substring(command.Length).TrimStart() : "";
            string userId;
            if (!parameters.TryGetValue("user_id", out userId)) parameters.TryGetValue("userId", out userId);
            _ = PublishAsync(site, name, userId, input);
        }
        private async Task PublishAsync(string site, string name, string userId, string input) {
            try {
                await extension.PublishAsync("message", new { text = input, length = input.Length, hasText = input.Length > 0 },
                    extension.CancellationToken, new ScriptEventOrigin { Site = site, UserId = userId, UserName = name });
            } catch (OperationCanceledException) { }
            catch (Exception ex) { extension.Log("Publish failed: " + ex.Message); }
        }
    }
}
```

Каждый автономный скрипт компилируется отдельно, поэтому имя класса `RutonyChat.Script` можно оставить. Не объединяйте несколько самостоятельных скриптов с таким классом в один файл.

### Настройка триггера для примера

После подключения скрипта:

1. Создайте новый триггер.
2. В **События → Скрипты → имя вашего пресета** выберите **«Сообщение примера»**.
3. В условиях выбранного события добавьте **«Есть текст» → равно → Да**. Альтернативный вариант: **«Длина текста» → больше → 0**.
4. В **Действия → Скрипты → имя вашего пресета** добавьте **«Оформить текст»**.
5. В параметре действия **«Текст»** кнопкой `$` выберите **«Данные события скрипта → Текст»**.
6. Оставьте префикс `Результат: ` и включите заглавные буквы.
7. Следующим действием добавьте **«Ответить в чат»**. Укажите подключённую площадку в поле **«Источник»**.
8. В тексте ответа кнопкой `$` выберите **«Результат действия скрипта → Готовый текст»**.
9. Установите режим действий **«Все по порядку»**, включите и сохраните триггер.

Ожидаемое поведение:

| Сообщение | Результат |
| --- | --- |
| `!extension привет` | Бот отвечает: `Результат: ПРИВЕТ` |
| `!extension` | Событие получено, но условие «Есть текст» не выполнено; действия не запускаются |
| Обычное сообщение | Скрипт не публикует событие примера |

Если в строковом параметре автономного скрипта указать другую команду, она заменит `!extension`.

## Болванка для своего расширения

Если нужен свой источник или своё действие, начните с этой заготовки. Сохраните её в отдельный `.cs`-файл и подключите через **«Автономные скрипты»**, как описано выше.

В болванке уже объявлены одно событие с текстовым полем и одно действие с параметром и результатом. Она сама не генерирует события: подключите свой источник в `StartAsync` и вызывайте `PublishMyEventAsync`, когда от него приходят данные. Обработчик действия пока просто возвращает входной текст.

```csharp
using System.Threading;
using System.Threading.Tasks;
using RutonyChat.Scripting;

namespace RutonyChat {
    // Каждый автономный скрипт компилируется отдельно: имя класса Script можно оставить.
    public sealed class Script : ITriggerExtension {
        private ITriggerExtensionContext extension;

        // Необязательно. Здесь доступны параметры из формы автономного скрипта.
        public void InitParams(string parameters) {
        }

        public void Register(ITriggerExtensionContext context) {
            extension = context;

            // ID не меняйте после создания триггеров. Name и Description менять можно.
            context.RegisterEvent(new ScriptEventDescriptor {
                Id = "my_event",
                Name = "Моё событие",
                Description = "Замените описанием своего источника",
                Fields = new[] {
                    new ScriptField("text", "Текст события", ScriptFieldType.Text)
                }
            });

            context.RegisterAction(new ScriptActionDescriptor {
                Id = "my_action",
                Name = "Моё действие",
                Description = "Замените описанием своего действия",
                Parameters = new[] {
                    new ScriptField("text", "Текст", ScriptFieldType.Text)
                },
                Results = new[] {
                    new ScriptField("result", "Результат", ScriptFieldType.Text)
                }
            }, ExecuteAsync);
        }

        public Task StartAsync(CancellationToken cancellationToken) {
            // Здесь подключите свой источник: подпишитесь на события, запустите опрос и т. п.
            // Для фоновой работы используйте extension.CancellationToken.
            // Пока источник не подключён, болванка сама события не публикует.
            return Task.CompletedTask;
        }

        // Вызывайте этот метод из обработчика своего источника и ожидайте завершения.
        private Task PublishMyEventAsync(string text) {
            // Имена и типы полей должны соответствовать Fields события my_event.
            return extension.PublishAsync("my_event", new { text = text }, extension.CancellationToken);
        }

        private Task ExecuteAsync(IScriptActionContext action, CancellationToken cancellationToken) {
            cancellationToken.ThrowIfCancellationRequested();
            string text = action.Parameters.GetString("text");

            // Здесь выполните своё действие. Пока результат просто повторяет входной текст.
            // Для асинхронной операции сделайте метод async и используйте await с токеном.
            action.SetResult("result", text);
            // Результат доступен следующим действиям через $local.script.result.
            return Task.CompletedTask;
        }

        public Task StopAsync(CancellationToken cancellationToken) {
            // Отпишитесь от событий, закройте подключения и освободите ресурсы источника.
            // Токен extension.CancellationToken к этому моменту уже отменён.
            return Task.CompletedTask;
        }
    }
}
```

Что заменить:

- В `Register` — идентификаторы, названия, описания и наборы полей вашего события и действия.
- В `StartAsync` — подключение источника: подписку на события, опрос сервиса или другую фоновую работу.
- В `PublishMyEventAsync` — данные, передаваемые событию. Имена и типы должны совпадать с объявленными `Fields`.
- В `ExecuteAsync` — код своего действия и заполнение объявленных `Results` через `SetResult`.
- В `StopAsync` — отписку от событий и освобождение ресурсов.

Если нужны только события или только действия, удалите ненужную регистрацию и связанные с ней методы. `InitParams` также можно удалить, если параметры автономного скрипта не используются.

Болванка и полный пример выше — **два самостоятельных скрипта**. Не вставляйте их в один файл: оба содержат класс `RutonyChat.Script`.

## Как устроена регистрация

Метод `Register` объявляет возможности скрипта:

```csharp
public void Register(ITriggerExtensionContext context)
{
    // context.RegisterEvent(...);
    // context.RegisterAction(..., ExecuteAsync);
}
```

В нём регистрируются описания событий и действий. Подключать внешний источник, запускать фоновый опрос и публиковать события следует после регистрации — например, в `StartAsync`.

У события и действия есть:

| Свойство | Назначение |
| --- | --- |
| `Id` | Постоянный технический идентификатор |
| `Name` | Название в редакторе |
| `Description` | Описание, помогающее выбрать элемент в дереве |
| `Names` / `Descriptions` | Переводы названия и описания по кодам языков |

**Не меняйте `Id`, если элемент уже используется в сохранённых триггерах.** Название и описание можно менять независимо от идентификатора.

Идентификаторы событий и действий начинаются со строчной латинской буквы и могут содержать строчные латинские буквы, цифры, `_`, `-` и точку; максимальная длина — 96 символов. Например: `my_event`, `game.match_finished`, `lights.set_color`.

Разные пресеты одного файла скрипта имеют независимые пространства имён. Переименование существующего пресета сохраняет связи с триггерами. Удаление пресета и создание нового создаёт другой экземпляр расширения.

## Поля событий, параметры и результаты

Для описания значения используется `ScriptField`:

```csharp
new ScriptField("count", "Количество", ScriptFieldType.Number)
```

Доступны три типа:

| Тип | Значение | Чтение параметра действия |
| --- | --- | --- |
| `ScriptFieldType.Text` | Текст | `GetString("name")` |
| `ScriptFieldType.Number` | Число `decimal` | `GetNumber("name")` |
| `ScriptFieldType.Boolean` | `true` или `false` | `GetBoolean("name")` |

Для целочисленного параметра можно использовать `GetInt32("name")`. Метод проверяет, что значение целое и помещается в `Int32`.

Идентификатор поля начинается с латинской буквы или `_`, затем допускает латинские буквы, цифры и `_`. Максимальная длина — 64 символа. В коде всегда используется `Id`, например `count`, а пользователь видит название «Количество».

По умолчанию поле обязательное. Дополнительно можно задать значение по умолчанию, сделать поле необязательным или предложить текстовые варианты выбора:

```csharp
new ScriptField("volume", "Громкость", ScriptFieldType.Number)
{
    DefaultValue = 80
};

new ScriptField("comment", "Комментарий", ScriptFieldType.Text)
{
    Required = false
};

new ScriptField("mode", "Режим", ScriptFieldType.Text)
{
    DefaultValue = "normal",
    Choices = new[] { "normal", "quiet", "loud" }
};
```

Если необязательное значение отсутствует и у него нет значения по умолчанию, не обращайтесь к нему через `GetString` и другие методы чтения без обработки отсутствия. Для параметров, которые обработчик читает всегда, удобнее задать `DefaultValue`.

Поля должны содержать скалярные значения. Объекты и массивы вместо объявленного текста, числа или флага не принимаются. Для строкового представления чисел используется точка как десятичный разделитель.

## Как опубликовать событие

Скрипт передаёт локальный `Id` события и объект с объявленными полями:

```csharp
await extension.PublishAsync(
    "message",
    new
    {
        text = "Привет",
        length = 6,
        hasText = true
    },
    extension.CancellationToken);
```

Названия свойств должны совпадать с `Id` полей из `Fields`. Нельзя передать необъявленные поля; обязательные поля должны присутствовать, если для них нет значения по умолчанию. Типы проверяются перед публикацией.

Публикация передаёт событие движку. Он выбирает подходящие активные триггеры и проверяет их условия. Сам факт публикации не означает, что действия обязательно выполнятся.

Если источник связан со зрителем и площадкой, можно передать происхождение события:

```csharp
var origin = new ScriptEventOrigin
{
    Site = "twitch",
    Channel = channel,
    UserId = userId,
    Login = login,
    UserName = displayName
};

await extension.PublishAsync(
    "message",
    new { text = input, length = input.Length, hasText = input.Length > 0 },
    extension.CancellationToken,
    origin);
```

Здесь `channel`, `userId`, `login`, `displayName` и `input` — данные, полученные вашим источником. `Site` задаётся внутренним именем площадки, например `twitch`, а не её отображаемым названием. Передавайте настоящий ID и логин, если источник их предоставляет: отображаемое имя не заменяет достоверный идентификатор пользователя.

## Условия и подстановки

Отдельный обработчик скриптового условия не нужен. Редактор использует тип поля события:

- для числа доступны числовые сравнения;
- для текста — текстовые проверки;
- для логического значения — сравнение с «Да» или «Нет».

Эти условия можно объединять в обычные группы с режимами «Все» и «Любое» и связывать с действиями.

Значения полей вставляются кнопкой `$`. Технический путь подстановки содержит идентификатор события, поэтому лучше выбирать поле из дерева, а не составлять путь вручную. Одноимённые поля разных расширений при этом не смешиваются.

## Как выполнить действие и вернуть результат

При регистрации действия указывается метод, который должен быть вызван движком:

```csharp
context.RegisterAction(descriptor, ExecuteAsync);
```

Обработчик получает параметры конкретной карточки и токен отмены:

```csharp
private Task ExecuteAsync(
    IScriptActionContext action,
    CancellationToken cancellationToken)
{
    cancellationToken.ThrowIfCancellationRequested();

    string text = action.Parameters.GetString("text");
    string result = text.ToUpperInvariant();

    action.SetResult("result", result);
    return Task.CompletedTask;
}
```

Поле `result` должно быть объявлено в `Results` описания действия. Обязательные результаты необходимо заполнить до завершения обработчика.

Следующее действие может использовать результат:

```text
$local.script.result
```

В интерфейсе его также можно выбрать кнопкой `$`. Используйте режим **«Все по порядку»**, когда одно действие подготавливает данные для следующего.

Результаты хранятся в рамках текущего выполнения. Следующее скриптовое действие заменяет набор `local.script`. Если результат потребуется позже, предварительно сохраните нужное значение в переменную.

**Условия триггера и групп вычисляются до действий.** Поэтому результат уже выполненного действия нельзя использовать как условие, которое должно было решать, запускать ли это действие.

## Запуск, остановка и фоновая работа

| Метод | Когда вызывается |
| --- | --- |
| `InitParams` | Если реализован — для получения настроек автономного скрипта перед регистрацией |
| `Register` | При загрузке расширения, для объявления событий и действий |
| `StartAsync` | После активации регистраций, для запуска своего источника |
| `StopAsync` | При остановке расширения, для освобождения ресурсов |

`StartAsync` и `StopAsync` можно не реализовывать, если дополнительная работа при запуске и остановке не нужна. У них есть стандартная пустая реализация.

Для фонового опроса используйте асинхронное ожидание и токен контекста:

```csharp
public async Task StartAsync(CancellationToken cancellationToken)
{
    while (true)
    {
        await Task.Delay(TimeSpan.FromSeconds(5), cancellationToken);

        // Получите данные от своего источника.
        // await extension.PublishAsync("my_event", data, cancellationToken);
    }
}
```

Этот фрагмент заменяет пустой `StartAsync` и требует `using System;`. Сетевым операциям тоже передавайте токен отмены. Если используется подписка на события или открыто подключение, освободите их в `StopAsync`.

При отключении токен `extension.CancellationToken` отменяется до вызова `StopAsync`. Токен, переданный самому `StopAsync`, предназначен для ограниченного по времени завершения очистки. Поздние публикации и результаты от остановленного экземпляра не принимаются.

Отмена произвольного пользовательского C# кооперативная: обработчик должен учитывать токен. Программа не может принудительно прервать код, который его игнорирует.

## Перевод названий и описаний

Для названий и описаний событий, действий и полей можно задать переводы:

```csharp
new ScriptField("text", "Текст", ScriptFieldType.Text)
{
    Description = "Исходный текст сообщения",
    Names = new Dictionary<string, string>
    {
        { "en", "Text" }
    },
    Descriptions = new Dictionary<string, string>
    {
        { "en", "Original message text" }
    }
};
```

Ключ словаря — код языка веб-интерфейса, например `en` или `ru-RU`. Если перевода нет, используются основные `Name` и `Description`. Идентификаторы и названия свойств передаваемых данных переводить не нужно.

## Проверка и диагностика

В предпросмотре триггера можно ввести тестовые значения объявленных полей и проверить условия и подстановки параметров. **Обработчик действия скрипта при предпросмотре не вызывается.** Вместо настоящих результатов показываются обозначения подстановок. Для проверки внешнего действия нужен реальный запуск триггера.

Для собственных сообщений используйте:

```csharp
extension.Log("Источник подключён");
action.Log("Действие выполнено");
```

Сообщения скрипта попадают в журнал с префиксом `[Triggers:Script]`. Общий журнал триггеров использует `[Triggers]`: по нему можно проследить получение события, проверки условий и результат действия.

Если событие или действие не появились в дереве, проверьте, что скрипт включён, скрипты обновлены и в журнале нет ошибки компиляции или регистрации. Для источника из `NewMessageEx` должен быть включён приём сообщений у автономного скрипта.

Если событие получено, но действие не запускается, проверьте активность триггера, его условия, шанс и паузу между запусками. Для ответа в чат проверьте подключение бота и выбранный источник отправки.

При отключении расширения настройки триггера не удаляются. После повторного включения и обновления того же автономного пресета его элементы снова становятся доступными. Изменения файла скрипта применяются после обновления/перезапуска автономных скриптов.

В текущем варианте поддерживаются скалярные поля и обычный выбор подходящих событий. Последовательность нескольких источников расширения в режиме событий «Все по порядку» пока не поддерживается.
