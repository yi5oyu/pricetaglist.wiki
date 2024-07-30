# Docker
    Docker는 애플리케이션을 컨테이너화하여 개발, 배포, 실행을 간소화

- Docker image    
애플리케이션과 모든 소프트웨어 의존성을 캡슐화한 바이너리 데이터   
코드, 런타임, 라이브러리, 환경 변수 등 애플리케이션 실행에 필요한 모든 요소 포함    
모든 도커 환경에서 일관되게 실행될 수 있는 패키지   
    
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

[Dockerfile 자세한 설명보기](https://github.com/yi5oyu/Study/blob/main/Docker/DockerFile)

## Docker Hub
    Docker 이미지 저장소 서비스. 공유하고 관리
    Docker와 관련된 공식 이미지 제공

