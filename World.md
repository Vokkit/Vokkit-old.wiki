## 월드
Vokkit의 월드는 Vokkit의 최상위 폴더/worlds 폴더에 txt 파일로 저장되어 있습니다.
Vokkit에서 제공하는 exit 명령을 사용하지 않고 Vokkit을 강제 종료할 경우 월드가 저장되지 않을 수 있습니다.

Vokkit은 worlds 폴더에 있는 모든 txt 파일을 읽어 각각 월드로 불러오나, 현재는 1개의 월드만 지원합니다.

불러올 월드가 없는 경우 world.txt 폴더에 랜덤한 월드가 생성됩니다,
## 월드 포맷
월드는 `x,y,z,id` 포맷으로 한 줄씩 작성해 주시면 됩니다.
ex)
```
4,0,0,1
5,0,0,1
6,0,0,2
```
->

![World](https://imgur.com/download/gNuKA3e)

