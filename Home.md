Модуль **SnowPro.Shared.ServiceLogger** реализует собственный логгер с применением шаблона Наблюдатель (Observer), а также обёртку над Serilog для централизованного логирования:

🔧 1. Интерфейс: IServiceLogger
```code
public interface IServiceLogger : IObservable<ServiceLogMessage>
{
    void LogError(Exception exception, string message);
    void LogError(string message);
    void LogWarning(string message);
    void LogInformation(string message);
    void LogDebug(string message);
    void LogTrace(string message);
}
```
Расширяет IObservable<ServiceLogMessage>, позволяя подписчикам получать события логирования.

Предоставляет привычные методы логирования (Error, Info, Debug, Trace и т.д.).

Используется как фасад для других компонентов: централизует логирование в приложении.

🧠 2. Основная реализация: ServiceLogger
```code
public class ServiceLogger : IServiceLogger
{
    private readonly HashSet<IObserver<ServiceLogMessage>> _subscribers = [];

    public IDisposable Subscribe(IObserver<ServiceLogMessage> observer)
    {
        if (!_subscribers.Contains(observer))
            _subscribers.Add(observer);

        return new UnSubscriber(_subscribers, observer);
    }

    private void Log(string message, ServiceLogType logType)
    {
        foreach (var subscriber in _subscribers)
            subscriber?.OnNext(new ServiceLogMessage(message, logType));
    }

    // публичные методы логирования: LogError, LogInformation, и т.д.
}
```
Хранит список подписчиков (_subscribers) и нотифицирует их при логировании.

Использует ServiceLogMessage — простой record с Message и LogType.

Каждый вызов LogX(...) вызывает Log(...), который рассылает сообщение.

🔗 3. Класс UnSubscriber
```code
internal class UnSubscriber : IDisposable
{
    private readonly HashSet<IObserver<ServiceLogMessage>> _subscribers;
    private readonly IObserver<ServiceLogMessage> _subscriber;

    public void Dispose()
    {
        _subscribers.Remove(_subscriber);
    }
}
```
Управляет удалением подписчиков, когда отписка происходит (например, через using или вручную).

📦 4. Обёртка: LogWrapper
```code
public class LogWrapper
{
    public static readonly object _locker = new ();

    public LogWrapper(Serilog.ILogger logger, IServiceLogger serviceLogger)
    {
        serviceLogger.Subscribe(new Observer(logger));
    }

    private sealed class Observer : IObserver<ServiceLogMessage>
    {
        public void OnNext(ServiceLogMessage value)
        {
            lock (_locker)
            {
                switch (value.LogType)
                {
                    case ServiceLogType.Information:
                        _logger.Information(value.Message); break;
                    case ServiceLogType.Warning:
                        _logger.Warning(value.Message); break;
                    case ServiceLogType.Error:
                        _logger.Error(value.Message); break;
                }
            }
        }
    }
}
```
Связывает ServiceLogger с Serilog.

Создаёт внутренний Observer, подписывается и обрабатывает входящие сообщения через Serilog.

lock (_locker) — синхронизация доступа, чтобы избежать коллизий при многопоточном логировании.

🧩 Используемые шаблоны проектирования:

Шаблон	Где реализован
Observer	ServiceLogger + Observer + IObservable<T>
Adapter	LogWrapper.Observer адаптирует ServiceLogMessage к Serilog
Singleton (вероятно)	ServiceLogger может быть зарегистрирован как singleton в DI
Facade	IServiceLogger абстрагирует внутреннюю реализацию
🎯 Назначение и плюсы
✅ Централизованное логирование, легко интегрируемое в любые модули.

✅ Возможность расширения (добавить других подписчиков, например, лог в файл, БД, телеграм).

✅ Отделение логики от инфраструктурных реализаций (Serilog изолирован).

✅ Удобное тестирование и подмена логгера при необходимости.