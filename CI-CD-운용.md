## 개요


## 배포 flow
1. Code Push: 개발자가 GitLab에 코드를 올립니다.
2. CI Pipeline: Jenkins가 이를 감지하여 빌드/테스트를 수행하고, 생성된 Docker 이미지를 Harbor로 전송(Push)합니다.
3. Manifest Update: Jenkins는 배포용 Git 저장소(혹은 GitLab 내 YAML 파일)의 이미지 태그 정보를 방금 빌드한 새 버전으로 수정합니다.
4. Sync (GitOps): ArgoCD가 Git 저장소의 YAML 파일 변경을 감지합니다.
5. Deployment: ArgoCD가 Kubernetes 클러스터에 접속하여 "Git에 정의된 상태"로 앱을 업데이트(Apply)합니다

1. 개발자가 GitLab에 코드 Push
2. Jenkins가 빌드 → Harbor에 이미지 Push (backend:4)
3. Jenkins가 Manifest 저장소에서 이미지 태그 업데이트 (backend:3 → backend:4)
4. ArgoCD가 Manifest 변경 감지
5. ArgoCD가 K8s에 새 이미지로 Deployment 업데이트
6. Pod 재시작 → 새 버전 서비스 실행

### 헬름 차트
- 쿠버네티스의 패키지 매니저(헬름)이 관리하는 차트
- 헬름은 쿠버네티스 애플리케이션의 생성, 패키징, 설정, 배포를 자동화

## 구축 단계
1. git 서버는 하나로 운영해도 되긴 하지만 보통 실무에서는 소스코드를 개발하는 개발용 git 저장소, 프로젝트를 관리하는 배포용 git 저장소 이렇게 2개를 운영함


## CI

### 1. gitlab
- gitlab에 제작한 소스코드 개발용 저장소에 push

### 2. Jenkins 솔루션 연동
- Jenkins에 gitlab, Harbor 연동 필요
- Jenkins의 관리화면에 접속하여 gitlab과 harbor의 접근용 credentials를 생성
- 총 3개의 Credentials를 생성해야 함 (소스코드 개발용 git 저장소, 배포용 git 저장소, Harbor)

1. [Jenkins] 연동용 개발용 git 저장소 Credentials 생성
- Jenkins 접속
- Jenkins 관리(우측 톱니바퀴 클릭) -> Credentials -> System(파란 글씨 클릭) -> Global credentials(파란 글씨 클릭) -> Add Credentials 클릭
- Credentials 정보 입력
  - Kind: Username with password (사용자 이름 및 비밀번호 검증 방식)
  - Username: 사용자 계정 ID
  - Password: gitlab에서 발급받은 access token 혹은 사용자 계정의 비밀번호
  - ID: 파이프라인에서 호출할 식별자 (ex. mybatis-cicd-test)

2. [Jenkins] 배포용 git 저장소, Harbor Credentials 생성
- 위의 방식과 동일하게 Credentials 생성 (Harbor 계정 및 배포용 git 서버)

3. [Jenkins] 플러그인 설치
- Jenkins 관리 -> Plugins -> Available plugins 
- Docker Pipeline, GitLab 이라는 이름의 플러그인 검색하여 설치가 안 되어 있다면 체크 후 install 클릭
- 설치가 끝나고 실행중인 작업이 없으면 jenkins 재시작 클릭

### 3. GitLab 저장소(Repo) 구조 설계 
- 소스코드 개발용 저장소
  - Jenkinsfile 제작
- 배포용 저장소

### 4. 실행 전 사전 구성 사항
1. [Harbor] 프로젝트 생성
- Harbor 로그인 -> 프로젝트 -> 새 프로젝트
- 프로젝트 이름: Jenkinsfile에서 설정했던 ID (ex. mybatis-harbor-cicd-test)
- 엑세스 레벨: 공개 시, 누구나 이 프로젝트에 대하여 읽기 권한이 부여되며 docker login을 수행 안해도됨
- 프로젝트 할당량 제한: -1
- 프록시 캐시: off

2. [Jenkins] Pipeline Job 생성
- 만약 gitlab이 self sign 방식이라면 jenkins에서 적용 필요
- Jenkins 관리 -> System -> Global properties
- Environment variables 체크 후 이름에 "GIT_SSL_NO_VERIFY", 값에 "true"로 설정 후 save

- Jenkins 접속 -> 새item 클릭
- 프로젝트 이름: mybatis-db-pipeline
- Pipeline 선택 후 다음으로

- Pipeline 설정
- Definition에서 드롭다운으로 Pipeline script from SCM 선택
- SCM: Git 선택
- Repository URL: 소스코드가 push된 git 주소
- Credentials: 추가했던 credentials 선택
- Branch Specifier: */main
- Script Path: Jenkinsfile
- Lightweight checkout 체크 해제 후 save 버튼 클릭  (셀프 싸인 사용 시)

3. [Jenkins] 빌드 실행
- "지금 빌드" 버튼 클릭
- 빌드 성공되면 Harbor의 프로젝트에 태그들이 떳는지 확인

## CD

- ArgoCD 에서 Self sign 저장소 등록
- Settings -> Repositories -> Connect Repo 접근 후 아래와 같이 설정 후 등록
- Connection method: VIA HTTPS
- Repository URL: git 저장소 https url
- Username: 사용자 이름
- Password: 비밀번호
- Skip server verification 체크 후 적용
 
### 1. Mainfest 제작
1. [Mainfest] 별도 저장소나 소스코드 저장소 안에 ArgoCD가 감지하여 kubernetis에 서비스 설정을 전달할 mainfest 제작
- 별도의 git 저장소를 만들거나 소스코드가 있는 저장소에 k8s-mainfests, helm-charts이라는 이름으로 된 폴더를 별도로 생성하여 그곳에 yaml 파일들을 제작하여야 함.
- k8s-mainfests 폴더 생성 및 yaml 파일 작성
- helm-charts 폴더 생성 및 yaml 파일 작성
- 해당 파일 작성 후 git에 push 및 Harbor에 올라가 있어야 함

### 2. [ArgoCD] 애플리케이션 생성
- New App 클릭 
- Application Name: namespace에서 할당했던 이름 (ex. mybatis-app)
- Project: default
- Repasitory url: mainfest가 있는 git 저장소
- Revision: main
- Path: yaml이 있는 폴더 경로 ex. k8s-manifests (또는 Helm 사용 시 helm-charts/mybatis-app)
- Cluster URL: https://kubernetes.default.svc
- Namespace: namespace에서 할당했던 이름 (ex. mybatis-test)
- Sync Option: Auto-Create Namespace 체크

### 3. [ArgoCD] Sync 확인
- 앱이 생성되면 들어가서 SYNC 버튼 클릭 -> SYNCHRONIZE 버튼 클릭
- Sync 중에 fail이 발생하여 상세 정보가 필요한 경우에는 상단의 DETAILS -> EVENTS 버튼을 클릭하여 메세지 확인

### 4. [kubernetis] 동작 확인
- 쿠버네티스에서 동작 확인
```
sudo kubectl get pods -n mybatis-test
```
- url 접속 테스트
- IP:nodePort

- 소스코드나 설정이 변경되었으면 pod를 재시작 해야 함
```
sudo kubectl rollout restart deployment backend -n mybatis-test
```




- **참고 사항**
1. gitignore로 수행되는 것들(예를 들어서 DB 테이블 생성이나 인증서 생성 등) docker 빌드 시, 스크립트로 생성되어 포함되게 해야 함

2. 태그 개수 제한 정책 설정
- Projects -> 제작한 harbor 프로젝트 클릭 -> 정책 -> 태그 보관 -> 규칙 추가 
- 태그 보관 규칙 추가에서 "아티팩트 수 또는 일수별" 드롭다운 클릭 -> 보관가장 최근에 푸시된 아티팩트 #개 선택 및 원하고자 하는 개수 클릭 후 추가 클릭
- "보관 규칙" 항목에 적용된 것 확인 후 "즉시 실행" 버튼을 눌러야 적용됨

3. 쿠바네티스에서 사용 중인 서비스 포트 확인
- 사용 중인 노드 포트 전체 확인
- Kubernetes NodePort 범위는 30000 ~ 32767
```
sudo kubectl get svc --all-namespaces | grep NodePort
sudo kubectl get svc --all-namespaces | grep -E "30300|30301|30302"
```

4. React 는 쿠버네티스로 돌릴 시 개발 모드가 아니라 프로덕션 모드로 돌려야 됨. (메모리 부족 관련으로 개발 모드에서는 실행이 되지 않음)

5. Jenkins가 Docker 소캣을 허용해야 함.
- Jenkins 도커 파일에 user: root 옵션이 추가되어 있거나 sudo chmod 666 /var/run/docker.sock 명령을 통하여 소캣 허용을 해야 함

6. Harbor SSL 오류
- 해당 메세지 발생 시
```
Error response from daemon: Get "https://192.168.0.12:7801/v2/": tls: failed to verify certificate: x509: certificate signed by unknown authority
```
- 아래와 같이 수행
```
echo '{"insecure-registries":["192.168.0.12:7801"]}' | sudo tee /etc/docker/daemon.json
sudo systemctl restart docker
cd /home/git/Docker/jenkins-compose
docker-compose restart
```










