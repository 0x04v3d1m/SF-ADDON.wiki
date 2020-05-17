# Chat
## Функции связанные с изменением чата SA:MP
### sampGetCommandNameByNumber(cmdNum)
```lua
string name = sampGetCommandNameByNumber(cmdNum)
```
Возвращает название команды по ее зарегистрированному номеру. (R1/R3)
### sampGetCurrentPagesize()
```lua
int pagesize= sampGetCurrentPagesize()
```
Возвращает значение /pagesize (R1/R3)
### sampGetChatMode()
```lua
int = sampGetChatMode()
```
Возвращает статус прорисовки чата (меняется с помощью F7) (0 - выключен, 1 - прозрачный чат, 2 - чат включен) (R1/R3)
### sampGetTimestamp()
```lua
uint8_t = sampGetTimestamp()
```
Возвращает статус включения /timestamp (R1/R3)
### sampSetCommandNameByNumber()
```lua
sampSetCommandNameByNumber(commandName, cmdNum)
```
Устанавливает команде имя по ее зарегистрированному номеру. (R1)
Пример:
```lua
sampSetCommandNameByNumber("exit", 1) -- функция изменит название команды /q, через /q теперь нельзя будет выйти из игры, можно через /exit
```
### sampSetPagesize()
```lua
sampSetPagesize(psize)
```
Устанавливает значение для /pagesize (может работать неправильно при больших значениях или очень маленьких) (R1/R3)
### sampSetChatMode()
```lua
sampSetChatMode(mode)
```
Устанавливает статус прорисовки чата (см. sampGetChatMode) (R1/R3) (в R3 может неправильно работать)
### sampSetTimestampStatus()
```lua
sampSetTimestampStatus(status)
```
Устанавливает статус включения /timestamp (R1)

### sampSendLog()
```lua
sampSendLog(type, text, prefix)
```
Отправляет в ChatLog новое сообщение (R1)

### sampAddChatMessage()
```lua
sampAddChatMessage(text, color)
```
Отправляет в чат сообщение (R3)

### sampRegisterChatCommand()
```lua
sampRegisterChatCommand(cmdName, cmdCallback)
```
Регистрирует новую команду (R3) (Внимание! В callback onExitScript следует удалять команду, чтобы при перезагрузке скрипт SAMP не крашнулся)

### sampDeleteChatCommand()
```lua
sampDeleteChatCommand(cmdName)
```
Удаляет зарегистрированную команду (R3)