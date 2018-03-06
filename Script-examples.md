# Transmission BitTorrent client status
Опрашивает [Transmission](https://transmissionbt.com) на удаленном сервере (медиацентре, домашнем кинотеатре и т.п.) с помощью [RPC](https://trac.transmissionbt.com/browser/trunk/extras/rpc-spec.txt). Отображает количество, процент и расчетное время активных загрузок. Если сервер не доступен, скрывает виджет полностью. Предполагает Realm Basic аутентификацию с именем пользователя и паролем *transmission* (если у вас пользователь и пароль, отличные от дефолтных - нужно исправить *dHJhbnNtaXNzaW9uOnRyYW5zbWlzc2lvbg==*). 
```lua
require('ru.revivedtablet.config.HttpLib')
require('ru.revivedtablet.config.JsonLib')

sessionId = nil

cfg = { widgets = {} }
cfg.widgets.w1 = widgetsFactory:create('clock')
cfg.widgets.w2 = widgetsFactory:create('inline', 'Torrent')

cfg.tasks = {}
cfg.tasks[60] = function()
  local authHdr = {Authorization = 'Basic dHJhbnNtaXNzaW9uOnRyYW5zbWlzc2lvbg=='}
  if sessionId then
    authHdr['X-Transmission-Session-Id'] = sessionId
  end
  local request = {method = "torrent-get", arguments={
      fields={"percentDone", "eta", "status"}}}
  local code, content, hdr = http.request('GET', 
     'http://192.168.1.43:9091/transmission/rpc', json.build(request), authHdr)
  if code == 409 then
    sessionId = hdr['X-Transmission-Session-Id']
  elseif code == 200 then
    local res = json.parse(content)
    if res.result == 'success' then
      local pct = 0
      local n = 0
      local eta = 0
      for i, v in ipairs(res.arguments.torrents) do
        if v.percentDone ~= 1 and v.status > 0 and v.status < 5 then
          pct = pct + v.percentDone
          n = n + 1
          eta = math.max(eta, v.eta)
        end 
      end     
      if n > 0 then
        cfg.widgets.w2:setTitle('BitTorrent (' .. n ..')')
        cfg.widgets.w2:setValue(string.format("%d%% %d:%02d ETA", 
           100 * pct / n, eta / 3600, eta % 3600 / 60))
      else
        cfg.widgets.w2:setTitle('BitTorrent')
        cfg.widgets.w2:setValue('No active')
      end
    end
  elseif code == 0 then
    cfg.widgets.w2:hide()
    log('error=' .. content)
  else 
    log('Response code=' .. code)
  end
end

return cfg
```
# Курсы валют
В данном примере курсы получаются из JavaScript-кода, ориентированного на работу с информером от http://www.forexpf.ru, который выглядит примерно так:
```javascript
for(var i=0; i<document.links.length; i++) { 
  if (document.links[i].href=="http://www.forexpf.ru/") { 
     document.getElementById("usrutd").innerHTML="57.1000"; 
     ...
     document.getElementById("pfdt2").innerHTML="07.03.2018"; 
     break;
  }
}
```
Естественно, скрипт на Lua выполнить JavaScript не может, поэтому рассматривает его как текст и вырезает нужные значения.
Показывается 4 виджета - курсы доллара США и евро к рублю на 2 дня.
```lua
require('ru.revivedtablet.config.HttpLib')

cfg = { widgets = {} }
cfg.widgets.w1 = widgetsFactory:create('clock')
cfg.widgets.wusd1 = widgetsFactory:create('inline', 'USD')
cfg.widgets.wusd2 = widgetsFactory:create('inline', 'USD')
cfg.widgets.weur1 = widgetsFactory:create('inline', 'EUR')
cfg.widgets.weur2 = widgetsFactory:create('inline', 'EUR')

cfg.tasks = {}
cfg.tasks[3600] = function()
  local js = http.get('https://informers.forexpf.ru/php/cbrf.php?id=01')
  if js then
    local t = {}
    for k, v in string.gmatch(js, 'ById%("([^"]+)"%)%.innerHTML="([^"]+)"') do
      t[k] = v
    end

    cfg.widgets.wusd1:setTitle('USD ' .. t['pfdt1'])

    cfg.widgets.wusd1:setValue(t['usrutd'])

    cfg.widgets.wusd1:setTitle('USD ' .. string.sub(t['pfdt1'], 1, 5))
    cfg.widgets.wusd1:setValue(string.sub(t['usrutd'], 1, 5))
    cfg.widgets.wusd2:setTitle('USD ' .. string.sub(t['pfdt2'], 1, 5))
    cfg.widgets.wusd2:setValue(string.sub(t['usrutm'], 1, 5))

    cfg.widgets.weur1:setTitle('Euro ' .. string.sub(t['pfdt1'], 1, 5))
    cfg.widgets.weur1:setValue(string.sub(t['eurutd'], 1, 5))
    cfg.widgets.weur2:setTitle('Euro ' .. string.sub(t['pfdt2'], 1, 5))
    cfg.widgets.weur2:setValue(string.sub(t['eurutm'], 1, 5))
  end
end

return cfg
```