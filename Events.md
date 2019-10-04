Приложение имеет встроенный web-сервер, на него можно направлять http-запросы, которые транслируются в lua-скрипт конфигурации. URL запросов имеет вид: **http://ip_address_tablet:8000/events/?param1=value1&...&paramN=valueN**. 

Обработчик входящих запросов - это Lua-функция, определенная в Lua-скрипте по ключу **events** таблицы конфигурации, вызывается при поступлении входящего http-запроса, единая для всех входящих запросов. Функции передается единственный аргумент - таблица с параметрами запроса:
* uri 
* remoteIp
* remoteHost
* method - GET, POST и т.д.
* params - таблица параметров запроса
* headers - таблица заголовков http-запроса

Пример обработки входящих запросов и отсылки уведомления в Telegram messenger не чаще 1 раза в 3 минуты, если параметр *gpioint1* равен 1:
```lua
config = {}
...

config.lastNotify = 0
config.events = function(e)
  if e.params['gpioint1'] == '1' then
    if (os.time() - config.lastNotify > 180) then
      http.get('https://api.telegram.org/your_token_here/sendMessage?chat_id=217323896&text=' .. http.encodeurl('Дверь открыта'))
      log('Notification sended')
    else
      log('Interrupt occured, but notification skipped')
    end
    config.lastNotify = os.time()
  end
end

return config
```