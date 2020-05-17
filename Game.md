# Game
## Функции связанные с изменением игрового процесса
### sampGetFPSLimit()
```lua
uint32_t FPS = sampGetFPSLimit()
```
Возвращает лимит частоты кадров (R1/R3)
### sampSetFPSLimit()
```lua
sampSetFPSLimit(uint32_t limit)
```
Устанавливает лимит частоты кадров. (не работает если выключен "Ограничитель кадров" в настройках игры) (R1/R3)
### sampGetHeadMoveStatus()
```lua
int status = sampGetHeadMoveStatus()
```
Возвращает статус включения поворота головы игрока. (R1/R3)
### sampSetHeadMoveStatus()
```lua
sampSetHeadMoveStatus(int bhead)
```
Устанавливает статус поворота головы игрока. (R1/R3)