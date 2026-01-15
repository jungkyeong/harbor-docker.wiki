## 개요


## 배포 flow
1. Code Push: 개발자가 GitLab에 코드를 올립니다.
2. CI Pipeline: Jenkins가 이를 감지하여 빌드/테스트를 수행하고, 생성된 Docker 이미지를 Harbor로 전송(Push)합니다.
3. Manifest Update: Jenkins는 배포용 Git 저장소(혹은 GitLab 내 YAML 파일)의 이미지 태그 정보를 방금 빌드한 새 버전으로 수정합니다.
4. Sync (GitOps): ArgoCD가 Git 저장소의 YAML 파일 변경을 감지합니다.
5. Deployment: ArgoCD가 Kubernetes 클러스터에 접속하여 "Git에 정의된 상태"로 앱을 업데이트(Apply)합니다

## 구축 단계

### 1. gitlab
- gitlab에 제작한 소스코드 push

### 2. Jemkins 솔루션 연동
- Jenkins에 gitlab, Harbor 연동 필요

**1. Jenkins - Gitlab**
- Jenkins 접속
- Jenkins 관리(우측 톱니바퀴 클릭) -> Credentials -> System(파란 글씨 클릭) -> Global credentials(파란 글씨 클릭) -> Add Credentials 클릭
- Credentials 정보 입력
  - 



