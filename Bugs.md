## Bugs
####
#### Item이 cursor slot에 있는 상태에서 종료시 item 소실
#### cursor slot 상태에서 우클릭시 item 소실
#### block hit중 다른 block hit시 color rollback x
####
***
####
## Pros
> ##### Game engine 사용 경험 (singletone, Rigidbody, Mesh, collider, AC, cam, instance, coroutine..)
> ##### C# script
> ##### Unity 최적화 기법 (batching, fill rate, draw call, texture atlas, occlusion cull, baking...)
> ##### game programming에 사용되는 design pattern
> ##### Design pattern, Code 분리의 필요성
> ##### Voxel map generation with noise
***
####
## Cons
> ##### Unity 낮은 라이센스로 profiler를 사용 못함.
> ##### Main thread에서 non async File IO 진행.
> ##### Shadow가 나타나지 않는 버그. 새 프로젝트로 package 이전으로 해결하였으나 원인 못찾음.
> ##### git ignore bug
> ##### FSM을 사용하였으나 소량의 행동추가에도 코드 가독성이 떨어짐.
> ##### code 분리 미숙
> ##### 확실한 game engine loop 내부 이해 X
> ##### collsion, batching, shader, static-dynamic, shadow, lights.... graphics등 겉으로만 이해

