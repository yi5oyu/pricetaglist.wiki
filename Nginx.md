# Nginx
    고성능 웹 서버, 리버스 프록시, 로드 밸런싱 등..

### WS(Web Server)
    정적 콘텐츠(HTML, CSS, JavaScript, 이미지 등)

### 리버스 프록시(Reverse Proxy)
    클라이언트 요청을 백엔드 서버로 전달

### 로드 밸런싱(Load Balancing)
    네트워크 트래픽을 여러 서버에 효율적으로 분산
    다양한 로드 밸런싱 알고리즘 지원 
[> 로드 밸런싱 전략](https://github.com/yi5oyu/Study/blob/main/WS/Nginx/Load%20Balancing/%EC%A0%84%EB%9E%B5)

## /etc/nginx/nginx.conf 설정 파일
 ### **nginx 폴더** 

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/fd4b57d5-606d-4939-9a98-beff7676d70d">

### **nginx.conf 파일** 
  
    # 주요 설정
    user nginx;
    worker_processes auto;
    error_log /var/log/nginx/error.log notice;
    pid /run/nginx.pid;

    events {
        # 각 프로세스가 동시에 처리할 수 있는 연결 수. 최대값
        worker_connections 1024;
    }

    http {
        # 생략..

        # include: 추가 설정 파일을 포함(파일이 삽입됨)
        # /etc/nginx/conf.d/ 폴더의 *.conf conf 확장자를 가진 파일을 포함시킴
        include /etc/nginx/conf.d/*.conf;

        server {
            # 생략..
        }
    }

[> nginx.conf 파일](https://github.com/yi5oyu/Study/blob/main/WS/Nginx/nginx.conf)

### **.conf 파일**

<img width="1280" alt="image" src="https://github.com/user-attachments/assets/ee2916bb-3fd1-42f9-baa2-e83260f1fd5e">
<img width="640" alt="image" src="https://github.com/user-attachments/assets/b2a60e0c-08d6-46f9-a777-7574a161b539">

[> .conf 파일 자세히 보기](https://github.com/yi5oyu/Study/blob/main/WS/Nginx/*.conf)

**.conf 파일이 include 지시문에 의해 nginx.conf 파일에 삽입됨**