[> AWS 시작하기](https://github.com/yi5oyu/Study/issues/1)

# 접속(PowerShell)

<img width="640" alt="image" src="https://github.com/user-attachments/assets/93df4d26-0097-43ae-9cc2-bd43db0310f7">

# 보안그룹

## 보안 규칙 생성

<img width="320" alt="image" src="https://github.com/user-attachments/assets/b5aaf850-30a9-4590-a014-0159f0c77d28">
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/eaee6d95-b666-4daa-9967-79df2544b3ab">

    인바운드 규칙: 외부에서 로컬 네트워크 또는 장치로 들어오는 트래픽을 제어
     -> 정의된 규칙에 따라 데이터 패킷을 필터링하고 허용 or 거부
    아웃바운드 규칙: 로컬 네트워크 또는 장치에서 외부 대상으로 나가는 트래픽 관리
     -> 승인된 데이터 패킷만 네트워크에서 나가도록 보장 (잠재적인 데이터 유출 / 악의적인 개체와 통신 방지)

## 공통 보안 그룹 규칙 관리

### EC2와 RDS에 공통적으로 사용되는 보안 규칙 생성

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/62e00a5e-5888-4a13-85c5-8e0be1844192">

- SSH, HTTP, HTTPS, 특정 포트     
    `SSH`: 포트 22. SSH를 통해 서버에 안전하게 연결할 수 있음    
    `HTTP`: 포트 80. 클라이언트와 서버 사이에 이루어지는 요청/응답(request/response) 프로토콜    
    `HTTPS`: 포트 443. 클라이언트와 서버 사이에 암호화된 데이터 전송을 허용     
    `TCP`: 포트 지정. 애플리케이션 사이에서 안전하게 데이터를 통신 (특정 애플리케이션에 대한 액세스를 허용)    

### RDS에 사용되는 보안 규칙

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/e60ea757-c9f7-42ef-bb13-9179d5c9dfb5">

- 허용된 특정 IP 3개와 공통적으로 사용되는 보안 규칙     
> 크롤링에 의해 IP가 차단 되었을 경우 IP 변경 후 보안 규칙을 추가해야 RDS에 접근할 수 있음


## 퍼블릭 엑세스

### 프리티어에서 정책 변경으로인해 IPv4 주소를 두개 이상 사용시 과금됨 

<img width="960" alt="image" src="https://github.com/user-attachments/assets/bb9ceb80-0125-4b90-95bc-a3bb9808d8ae">   

 - EC2와 RDS를 사용하는 경우 RDS의 DB인스턴스 IP주소 사용하지 않게 함

<img width="960" alt="image" src="https://github.com/user-attachments/assets/ff2a64ab-7d2a-42c7-87d0-c52295fb6572">    

 - EC2 내부에서 RDS에 연결할 수 있음
> pem 키 필요
