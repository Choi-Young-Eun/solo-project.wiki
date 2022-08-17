### 간략한 설명
* solo project의 일부 API Document 입니다.
* 모든 회원을 조회하는 요청과 특정 company type에 해당하는 회원들만 조회하는 요청 입니다.

### 1. 모든 회원 조회
<img width="949" alt="api1" src="https://user-images.githubusercontent.com/71817230/185054707-3987d6d7-9aab-4d3d-a984-e63138cdb771.png">
* Response의 Body 부분 예시입니다.
<img width="869" alt="api2" src="https://user-images.githubusercontent.com/71817230/185054715-9d6fea38-49b2-40fa-a463-ab6052b79440.png">

### 2. 특정 타입에 맞는 회원 조회
 * 요청 시, parameter로 type을 받아서 그에 맞는 회원들을 Member 테이블에서 조회합니다.
<img width="947" alt="api3" src="https://user-images.githubusercontent.com/71817230/185054718-de020cf9-f22d-4d46-9333-925ec4020e39.png">
 * Response의 Body 부분 예시입니다.
<img width="847" alt="api4" src="https://user-images.githubusercontent.com/71817230/185054720-2ca3feff-3f2c-414f-b378-4a9dd9435e9e.png">
