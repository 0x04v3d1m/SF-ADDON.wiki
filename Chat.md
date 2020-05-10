# Chat
## Функции связанные с изменением чата SA:MP
### sampGetCommandNameByNumber(cmdNum)
```lua
string name = sampGetCommandNameByNumber(cmdNum)
```
Возвращает название команды по ее зарегистрированному номеру.
### sampGetCurrentPagesize()
```lua
int pagesize= sampGetCurrentPagesize()
```
Возвращает значение /pagesize
### sampGetChatMode()
```lua
int = sampGetChatMode()
```
Возвращает статус прорисовки чата (меняется с помощью F7) (0 - выключен, 1 - прозрачный чат, 2 - чат включен)
### sampGetTimestamp()
```lua
uint8_t = sampGetTimestamp()
```
Возвращает статус включения /timestamp
### sampSetCommandNameByNumber()
```lua
sampSetCommandNameByNumber(commandName, cmdNum)
```
Устанавливает команде имя по ее зарегистрированному номеру.
Пример:
```lua
sampSetCommandNameByNumber("exit", 1) -- функция изменит название команды /q, через /q теперь нельзя будет выйти из игры, можно через /exit
```
### sampSetPagesize()
```lua
sampSetPagesize(psize)
```
Устанавливает значение для /pagesize (может работать неправильно при больших значениях или очень маленьких)
### sampSetChatMode()
```lua
sampSetChatMode(mode)
```
Устанавливает статус прорисовки чата (см. sampGetChatMode)
### sampSetTimestampStatus()
```lua
sampSetTimestampStatus(status)
```
Устанавливает статус включения /timestamp