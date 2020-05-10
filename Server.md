# Server
## Функции связанные с настройками сервера SA:MP
### sampGetNametagStatus()
```lua
bool status = sampGetNametagStatus()
```
Возвращает статус прорисовки ников
### sampGetLanMode()
```lua
int status = sampGetLanMode()
```
Возвращает статус включения LAN на сервере
### sampGetCJWalkStatus()
```lua
uint8_t status = sampGetCJWalkStatus()
```
Возвращает статус включения стандартных анимаций на сервере
### sampGetWorldBoundaries()
```lua
float:x_max, x_min, y_max, y_min = sampGetWorldBoundaries()
```
Возвращает координаты границ мира.
### sampGetGlobalGravity()
```lua
float gravity = sampGetGlobalGravity()
```
Возвращает текущую гравитацию сервера.
### sampGetStatusDisableInteriorEnterExits()
```lua
uint8_t status = sampGetStatusDisableInteriorEnterExits()
```
Возвращает статус включения стандартных пикапов входа/выхода
### sampGetNametagRenderDistance()
```lua
float distance = sampGetNametagRenderDistance()
```
Возвращает дистанцию прорисовки ников
### sampGetNametagsRenderStatusBehindWalls()
```lua
uint8_t status= sampGetNametagsRenderStatusBehindWalls()
```
Возвращает статус прорисовки ников через стены
### sampSetNametagStatus()
```lua
sampSetNametagStatus(bool status)
```
Устанавливает статус включения прорисовки ников
### sampSetWorldBoundaries
```lua
sampSetWorldBoundaries(float:x_max, x_min, y_max, y_min)
```
Устанавливает координаты границ мира (не работает в интерьерах)
### sampSetNametagRenderDistance
```lua
sampSetNametagRenderDistance(float:distance)
```
Устанавливает дистанцию прорисовки ников
### sampSetNametagsRenderStatusBehindWalls
```lua
sampSetNametagsRenderStatusBehindWalls(float:status)
```
Устанавливает статус прорисовки ников через стены.