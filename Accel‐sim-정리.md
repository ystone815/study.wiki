### Astra-sim
<img width="773" height="408" alt="image" src="https://github.com/user-attachments/assets/57969d73-945f-41e0-bc5c-f1d72362bd76" />

대규모 GPU Node들의 동작 모델링
Accel-sim보다는 상위 추상화 되어 있음



### Accel-Sim
<img width="1120" height="525" alt="image" src="https://github.com/user-attachments/assets/f828732d-d2b8-4ad8-9a02-6762e863e367" />

GPU의 Micro-architecture 반영
GPGPU-Sim에서 발전됨
SM/Warp 동작을 디테일하게 공부하기 좋음
GPGPU-Sim : University of British Columbia)의 Tor M. Aamodt 교수
Accel-Sim : Tor M. Aamodt 교수와 퍼듀 대학교(Purdue University)의 Timothy G. Rogers 교수 협업



### GPU Job 분배 순서



### Warp내 Thread들의 SIMT 동작 방식
<img width="705" height="794" alt="image" src="https://github.com/user-attachments/assets/53846943-1d31-4804-82ce-c3cd0759f53c" />

<img width="654" height="946" alt="image" src="https://github.com/user-attachments/assets/afe2c48a-c62e-4fa6-8c62-51cac58ac126" />

다른 Function을 수행하려면 분기가 발생함


### SIMT와 다른 Function 실행
<img width="650" height="729" alt="image" src="https://github.com/user-attachments/assets/c621a0fa-50a6-46e2-98da-4363238aa34c" />

Function 안에서 분기를 해버리면 성능 저하가 생김

<img width="773" height="682" alt="image" src="https://github.com/user-attachments/assets/985d3733-c743-40b7-9f08-cdc4b0771238" />

따라서 Warp별로 다른 Function을 할당하는게 가장 효과적




