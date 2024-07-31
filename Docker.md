# Docker
    Docker는 애플리케이션을 컨테이너화하여 개발, 배포, 실행을 간소화

- Docker image    
애플리케이션과 모든 소프트웨어 의존성을 캡슐화한 바이너리 데이터   
코드, 런타임, 라이브러리, 환경 변수 등 애플리케이션 실행에 필요한 모든 요소 포함    
모든 도커 환경에서 일관되게 실행될 수 있는 패키지   
    
- Docker Hub    
Docker 이미지 저장소 서비스. 공유하고 관리     
Docker와 관련된 공식 이미지 제공    

## Dockerfile
    # openjdk:17-jdk-alpine 이미지를 기반으로 새로운 이미지를 생성
    FROM openjdk:17-jdk-alpine
    # 컨테이너 내 작업 폴더를 /app으로 설정
    # 이후 명령들은 모두 이 폴더를 기준으로 실행
    WORKDIR /app
    # build/libs/ 폴더에 있는 모든 JAR 파일을 컨테이너의 /app/pricetaglist.jar로 복사
    COPY build/libs/*.jar pricetaglist.jar
    # 접근 가능한 포트 8888 오픈
    EXPOSE 8888
    # 컨테이너가 시작될 때 실행할 기본 명령을 지정
    # 컨테이너 시작 시 자동으로 실행
    ENTRYPOINT ["java","-jar","pricetaglist.jar"]

[> Dockerfile 더보기](https://github.com/yi5oyu/Study/blob/main/Docker/DockerFile)

## Docker Compose
    docker-compose.yml 파일을 사용해 다중 컨테이너 Docker 애플리케이션을 정의하고 관리
    단일 명령으로 여러 컨테이너를 관리

### docker-compose.yml

    # 
    version: '3.9'

    # 서비스 정의(app1, app2, nginx)
    services:
      # Dockerfile로 만들어진 이미지를 Docker-hub에서 불러옴
      app1:
        image: <dockerhub_username>/<repository_name>:<tag_name>
        container_name: app1
        # 환경 변수 설정
        environment:
          # 시간대 설정(서울)
          - TZ=Asia/Seoul
          # 서버 이름 지정
          - SERVER_NAME=p1
          # DB 설정
          - DB_URL=jdbc:mysql://<RDS 엔드 포인트>:3306/<DB 스키마>
          - DB_USERNAME=<ID>
          - DB_PASSWORD=<PW>
        # 호스트와 컨테이너 간의 포트를 매핑
        ports:
          # 호스트의 8888 포트를 컨테이너의 8888 포트에 매핑
          - "8888:8888"
        # 네트워크 연결
        networks:
          - app-network
        # 배포 설정
        deploy: 
          # 업데이트시 새 컨테이너 먼저 시작한 후 기존 컨테이너 중지
          update_config:
            order: start-first
      app2:
        image: <dockerhub_username>/<repository_name>:<tag_name>
        container_name: app2
        environment:
          - TZ=Asia/Seoul
          - SERVER_NAME=p2
          - DB_URL=jdbc:mysql://<RDS 엔드 포인트>:3306/<DB 스키마>
          - DB_USERNAME=<ID>
          - DB_PASSWORD=<PW>
        ports:
          - "8889:8888"
        networks:
          - app-network
        deploy:
         update_config:
           order: start-first
      # Docker-hub에서 nginx 공식 이미지 불러옴
      nginx:
        image: nginx:latest
        container_name: nginx
        ports:
          - "80:80"
          - "443:443"
        # 볼륨 매핑(호스트와 컨테이너)
        volumes:
          # docker-compose.yml 파일과 같은 폴더에 있는 *.conf 파일 매핑
          - ./pricetaglist.conf:/etc/nginx/conf.d/pricetaglist.conf
          # Let's Encrypt SSL 인증서 및 관련 파일 매핑
          - /etc/letsencrypt:/etc/letsencrypt
        # app1,2 시작된 후 nginx 시작(종료는 역순)
        depends_on:
          - app1
          - app2
        networks:
          - app-network

    # 모든 서비스가 같은 네트워크
    networks:
      - app-network
        driver: bridge

> Dockerfile로 만들어진 Docker image로 두 개의 컨테이너를 실행하고 Nginx를 이용하여 로드밸런싱

#### 실행 결과
 - docker-compose up    
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/fde54f7b-6d6f-43c3-b695-d4550d1dea98">

[> Docker Compose 더보기](https://github.com/yi5oyu/Study/tree/main/Docker/docker-compose) 

> *.conf 파일과 docker-compose.yml은 같은 폴더에 있어야함    
> 매핑: ./pricetaglist.conf:/etc/nginx/conf.d/pricetaglist.conf    
<img width="1280" alt="image" src="https://github.com/user-attachments/assets/4397b2e2-0f9c-48aa-bba9-22601256d132">

[> Nginx](https://github.com/yi5oyu/pricetaglist/wiki/Nginx)