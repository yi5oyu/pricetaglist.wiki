# CI
    Continuous Integration, 지속적 통합
    자동화된 빌드와 테스트를 통해 통합 문제를 조기에 발견하고 해결

## Travis CI
<details>
<summary>Travis를 이용한 설정</summary>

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
      - docker build --no-cache -t <dockerhub_username>/<repository_name> .
      # Docker Hub 로그인
      - echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
      # 빌드된 이미지 푸시
      - docker push <dockerhub_username>/<repository_name>
    # 빌드 결과 통보받을 이메일 주소 지정
    notifications:
      email:
        recipients:
          - <이메일주소>@gmail.com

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

</details>

## Git Actions
    YAML 파일을 통해 빌드 프로세스 설정
    테스트 자동화, 배포 자동화 기능 제공

- 환경 변수 설정
Settings > Secrets and Variables > Actions > New repository secret

<img width="360" alt="image" src="https://github.com/user-attachments/assets/b8c2949a-961a-43c8-8a39-36dbee5398b7">
<img width="960" alt="image" src="https://github.com/user-attachments/assets/1ada64a3-8195-40d4-b22d-b88bb4a2612c">

### ci.yml

- 파일 위치
 Repository > Actions > set up a workflow yourself > .github/workflows/.yml

    name: CI

    on:
      push:
        branches:
          - master
      pull_request:

    jobs:
      build:
        runs-on: ubuntu-latest
        # 단계별 실행
        steps:
          # 코드 확인
          - name: Checkout code
            uses: actions/checkout@v3
          # JDK 17 설정
          - name: Set up JDK 17
            uses: actions/setup-java@v3
            with:
              distribution: 'temurin'
              java-version: '17'
          # 실행 권한
          - name: Grant execute permission for gradlew
            run: chmod +x gradlew
          # 캐시 Gradle (빌드 속도 향상)
          - name: Cache Gradle packages
            uses: actions/cache@v3
            with:
              path: |
                ~/.gradle/caches
                ~/.gradle/wrapper
              key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
              restore-keys: |
                ${{ runner.os }}-gradle-
          # 빌드
          - name: Build with Gradle
            run: ./gradlew clean build
          # Docker 확장 기능(Buildx)
          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v2
          # 도커 허브 로그인
          - name: Login to Docker Hub
            uses: docker/login-action@v2
            with:
              username: ${{ secrets.DOCKER_USERNAME }}
              password: ${{ secrets.DOCKER_PASSWORD }}
          # 도커 빌드 푸시
          - name: Build and Push Docker image
            uses: docker/build-push-action@v4
            with:
              context: .
              push: true
              tags: ${{ secrets.DOCKER_USERNAME }}/${{ secrets.REPOSITORY_NAME }}
