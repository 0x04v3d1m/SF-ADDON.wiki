# Game
## Функции связанные с изменением игрового процесса
### sampGetFPSLimit()
```lua
uint32_t FPS = sampGetFPSLimit()
```
Возвращает лимит частоты кадров
### sampSetFPSLimit()
```lua
sampSetFPSLimit(uint32_t limit)
```
Устанавливает лимит частоты кадров. (не работает если выключен "Ограничитель кадров" в настройках игры)