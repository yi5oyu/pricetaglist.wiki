# CI
    Continuous Integration, 지속적 통합
    자동화된 빌드와 테스트를 통해 통합 문제를 조기에 발견하고 해결

## Travis CI
    YAML 파일을 통해 빌드 프로세스 설정
    테스트 자동화, 배포 자동화 기능 제공

- 환경 변수 설정
More options > Settings

<img width="1012" alt="image" src="https://github.com/user-attachments/assets/526c63f4-07a9-4567-b27e-bb933325d7ee">

<img width="1011" alt="image" src="https://github.com/user-attachments/assets/a3631be7-c33e-42d3-af33-4f04c35fd531">

<img width="308" alt="image" src="https://github.com/user-attachments/assets/db548778-cf8f-4383-964f-f3366ab799b8">

### .travis.yml
    # 프로젝트 언어
    language: java
    # JDK 버전
    jdk:
      - openjdk17
    # Docker 서비스를 빌드 환경에 추가(Docker 명령어 사)
    services:
      - docker
    # 빌드 전 실행되는 명령어(실행 권한을 부여)
    before_install:
      - chmod +x gradlew
    
    # 빌드 속도를 향상
    cache:
      # Gradle의 캐시 디렉토리를 지정
      directories:
        - "$HOME/.gradle/caches/"
        - "$HOME/.gradle/wrapper/"
    # 빌드 스크립트를 실행
    script:
      - "./gradlew clean build"
    # 빌드 성공 후 실행되는 스크립트
    after_success:
      # Docker 이미지를 빌드
      - docker build --no-cache -t yi5oyu/pricetaglist .
      # Docker Hub 로그인
      - echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
      # 빌드된 이미지 푸시
      - docker push yi5oyu/pricetaglist
    # 빌드 결과 통보받을 이메일 주소 지정
    notifications:
      email:
        recipients:
          - pricetaglist@gmail.com
  
    # 배포 단계 직전에 실행되는 명령어
    before_deploy:
      # 배포 과정의 충돌을 방지
      - git reset --hard
     # 배포 설정을 정의
     deploy:
      provider: script
      # 실제 배포를 수행할 스크립트를 지정
      script: bash scripts/mk.sh
      # 배포 실행 조건
      on:
        # master 브랜치 변경사항이 푸시될 때만 배포 실행
        branch: master

# CD
    Continuous Delivery/Deployment, 지속적 배포
    지속적인 서비스 제공 / 소프트웨어를 자동으로 배포