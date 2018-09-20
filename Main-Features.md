# Main Features
***
### - Voxel Map Generation
* Player 위치에 해당되는 map 파일이 없는 경우 Noise(Mathf.PerlinNoise)를 사용하여 새로 생성합니다.  
### ![Alt Text](https://media.giphy.com/media/BfatCbNb1i51ygxWnl/giphy.gif)
> Player 위치 변경시 맵 변화 ( 빠른 화면 )
### ![Alt Text](https://media.giphy.com/media/g0gARU5TgaqjUgFNNI/giphy.gif)
> Player가 보게 되는 block만 instantiate (from Object pool)
***
### - Coroutine Voxel Map Save & Load
* Player 위치에 해당되는 voxel map을 주기적으로 load하며 지정한 범위를 벗어난 경우 save합니다.
> #### Load : Prefab <- Memory <- File
> #### Save : Prefab -> Memory -> File
* 종료시 User inventory data, map을 저장합니다.
***
### - Voxel destroy & Drop item & Throw item
* Voxel Hit시 block item을 drop합니다.
### ![Alt Text](https://media.giphy.com/media/13adGqeE3FItu213aT/giphy.gif)
> drop Item 근접시 Item이 Player를 따라가며 일정 시간 뒤 획득
***
### - User Inventory with UGUI
* UGUI를 이용한 Inventory UI
***
### - Make item with crafting recipe
* 정해진 crafting recipe로 Item 생성
### ![Alt Text](https://media.giphy.com/media/cNIm8o5FsC11gsvrzN/giphy.gif)
> 새로운 아이템은 default image로 대체
***
### - Animation Controller
* FSM을 이용한 animation
### ![Alt Text](https://media.giphy.com/media/3ktSinAb6HTVr4l1ry/giphy.gif)
> jump & walk & slide & mining
***
### - Distinct attack range
* Camera raytracing dist with item
### ![Alt Text](https://media.giphy.com/media/1xlo43bZuIXxpMGPbN/giphy.gif)
> item 종류에 따른 attack 거리 조절
***