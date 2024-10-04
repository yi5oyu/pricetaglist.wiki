# CD

<details>
<summary>배포 스크립트</summary>
## 배포 스크립트


    # Bash 쉘을 사용하여 실행
    #!/bin/bash

    # $(ssh-agent -s): SSH 에이전트를 시작, 쉘 명령어 형식으로 필요한 환경 변수 설정 정보 출력
    # eval: 출력을 받아 실행
    eval $(ssh-agent -s)

    # Travis CI 환경 변수에서 Base64로 인코딩된 키를 디코딩하여 .pem 파일 생성
    echo "$EC2_KEY_BASE64" | base64 --decode > my-ec2-key.pem
    # 파일의 권한을 소유자만 읽을 수 있도록 변경
    chmod 400 my-ec2-key.pem

    # 키를 SSH 에이전트에 추가
    ssh-add my-ec2-key.pem

    # 이전 명령이 성공했는지 확인
    if [ $? -eq 0 ]; then

      # SSH 접속
      ssh -t -o StrictHostKeyChecking=no ec2-user@$EC2_INSTANCE_IP <<EOF
      # docker-compose.yml이 있는 docker 폴더로 이동
      cd ~/docker
      # 실행중인 docker-compose 중단 / 기존 이미지 삭제
      docker-compose down || true
      docker rmi -f <dockerhub_username>/<repository_name>:<tag_name> # :latest
      docker rmi -f <dockerhub_username>/nginx
      # 사용(참조)되지 않는 이미지의 ID 출력후 xargs 명령어로 그 이미지 ID 전달후 강제 삭제
      docker images -f "dangling=true" -q | xargs docker rmi -f
      # 
      docker-compose up -d --force-recreate
    EOF

    else
      # .pem 파일 삭제
      rm -f my-ec2-key.pem
    fi

    # 실행후 .pem 파일 삭제
    rm -f my-ec2-key.pem

    echo "종료"

## SSH 에이전트
 - SSH 프로토콜을 사용하여 원격 서버에 연결할 때 개인 키를 안전하게 관리하는 데 사용되는 프로그램
\
사용자의 개인 키를 메모리에 저장 (키를 직접 읽지 않음)


## 명령어
\
`-s`: 에이전트의 설정 정보를 쉘 명령어 형식으로 출력하도록 지시 (환경 변수를 설정)
\
`[ $? -eq 0 ]`: `$?` = 마지막으로 실행된 명령의 종료 상태. -eq = equal . 0 = true
\
`-t`: 의사 터미널을 강제로 할당. 대화형 세션 요구 / 특정 프로그램이 터미널에서 실행되는 것을 필요로 할 때 유용
\
&nbsp; 의사 터미널(Pseudo-terminal, PTY): 원격 연결 시 터미널 세션을 시뮬레이션. 
\
&nbsp; 사용자가 원격 시스템에 접속할 때 마치 로컬 터미널에서 작업하는 것처럼 느끼게 함
\
`-o`: 특정 구성 옵션을 설정. SSH 클라이언트 구성 파일(~/.ssh/config)에 설정 추가와 유사함
\
`StrictHostKeyChecking=no`: SSH 클라이언트가 원격 서버의 호스트 키를 확인하지 않도록 설정
\
&nbsp; SSH 연결 시 호스트 키 확인을 생략 (사용자 입력을 줄이고 자동화를 도와주는 기능) {보안 위험이 있음}
\
`ex) -o Port=2222: 포트번호 변경, -o ConnectTimeout=10: 타임아웃 시간 변경`
\
`-f`: 강제
\
`dangling`: 필터 옵션. 사용되지 않는 이미지(참조되지 않는 이미지)
\
`-q`: 이미지 ID만 출력 (출력 결과가 간결해짐)
\
`|(파이프 라인)`: 앞의 명령어 출력을 뒤의 명령어 입력으로 전달
\
`xargs`: 파이프라인으로 전달된 입력을 받아 명령어의 인자로 전달
\
`<<EOF ~ EOF`: 이 블록 내의 명령을 원격 시스템에서 실행

</details>

## Git Actions

    Continuous Deployment/Delivery, 지속적 배포/전달
    새로운 기능과 수정 사항을 빠르고 안정적으로 배포
    소프트웨어가 항상 배포 가능한 상태인지 확인. 릴리스 프로세스 자동화

### cd.yml

- 파일 위치   
Repository > Actions > set up a workflow yourself > .github/workflows/.yml  

[> cd.yml 바로가기](https://github.com/yi5oyu/pricetaglist/blob/master/.github/workflows/cd.yml)