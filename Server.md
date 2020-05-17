# Server
## Функции связанные с настройками сервера SA:MP
### sampGetNametagStatus()
```lua
bool status = sampGetNametagStatus()
```
Возвращает статус прорисовки ников (R1/R3/R4)
### sampGetLanMode()
```lua
int status = sampGetLanMode()
```
Возвращает статус включения LAN на сервере (R1/R3/R4)
### sampGetCJWalkStatus()
```lua
uint8_t status = sampGetCJWalkStatus()
```
Возвращает статус включения стандартных анимаций на сервере (R1/R3/R4)
### sampGetWorldBoundaries()
```lua
float:x_max, x_min, y_max, y_min = sampGetWorldBoundaries()
```
Возвращает координаты границ мира. (R1/R3)
### sampGetGlobalGravity()
```lua
float gravity = sampGetGlobalGravity()
```
Возвращает текущую гравитацию сервера. (R1/R3/R4)
### sampGetStatusDisableInteriorEnterExits()
```lua
uint8_t status = sampGetStatusDisableInteriorEnterExits()
```
Возвращает статус включения стандартных пикапов входа/выхода (R1/R3/R4)
### sampGetNametagRenderDistance()
```lua
float distance = sampGetNametagRenderDistance()
```
Возвращает дистанцию прорисовки ников (R1/R3/R4)
### sampGetNametagsRenderStatusBehindWalls()
```lua
uint8_t status= sampGetNametagsRenderStatusBehindWalls()
```
Возвращает статус прорисовки ников через стены (R1/R3/R4)
### sampSetNametagStatus()
```lua
sampSetNametagStatus(bool status)
```
Устанавливает статус включения прорисовки ников (R1/R3/R4)
### sampSetWorldBoundaries
```lua
sampSetWorldBoundaries(float:x_max, x_min, y_max, y_min) (R1)
```
Устанавливает координаты границ мира (не работает в интерьерах)
### sampSetNametagRenderDistance
```lua
sampSetNametagRenderDistance(float:distance)
```
Устанавливает дистанцию прорисовки ников (R1/R3/R4)
### sampSetNametagsRenderStatusBehindWalls
```lua
sampSetNametagsRenderStatusBehindWalls(float:status)
```
Устанавливает статус прорисовки ников через стены. (R1/R3/R4)