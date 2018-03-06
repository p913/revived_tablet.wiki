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
cfg.tasks[10] = function()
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