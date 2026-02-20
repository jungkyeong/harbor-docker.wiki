
# nexus 사용법

## 개요
1. 외부망에서 라이브러리를 준비한 후, Nexus로 저장한 다음에 인터넷이 없는 환경에서 사용하기 위한 방법

## 절차
### 1. 외부망에서 라이브러리 파일 준비

#### 단일 파일 다운로드
1. 아래의 페이지에 접속하여 jar과 pom 파일 다운로드
```
https://repo1.maven.org/maven2/
```
2. 예시
- 아래 링크로 접속하려 하는 경우 이렇게 구성됨
- https://repo1.maven.org/maven2/org/bouncycastle/bcprov-jdk18on/1.78.1/

```
        <dependency>
            <groupId>org.bouncycastle</groupId>
            <artifactId>bcprov-jdk18on</artifactId>
            <version>1.78.1</version>
            <scope>provided</scope>
        </dependency>
```

- 이중에 다운로드 받아야 할 파일은 bcprov-jdk18on-1.78.1.jar, bcprov-jdk18on-1.78.1.pom, bcprov-jdk18on-1.78.1-sources.jar(선택)

3. 파일 설명
- bcprov-jdk18on-1.78.1.jar: 실행 파일
- bcprov-jdk18on-1.78.1.pom: 라이브러리에 대한 메타데이터
- bcprov-jdk18on-1.78.1-sources.jar: 소스코드 파일로써 개발 시 내부 로직을 보고 싶다면 추가
- asc: 디지털 서명 파일이며 Nexus에 업로드 시, 알아서 생성해주기 때문에 불필요
- .md5, .sha1, .sha256: 다운로드 중, 파일이 깨지지 않았는지 확인하기 위한 해시값 파일
-javadoc.jar: 도움말 파일 

#### 다중 파일 다운로드
1. nexus-upload-script git 저장소 참고

### 2. Nexus 저장소 생성
1. Nexus 프록시 저장소 만들기
- Settings -> Repositories -> Create repository -> maven2(proxy) 생성
- Remote storage: https://repo1.maven.org/maven2/

2. Nexus 그룹 만들기
- Settings -> Repositories -> Create repository -> maven2(group) 생성
- 그룹의 Membrt repositories의 Members에 추가 후 save

### 3. 라이브러리 수동 업로드
- 외부망에서 가져온 파일을 Nexus에 업로드
1. Browse -> 저장소 Name 클릭 -> Upload component -> Choose file에 다운로드했던 파일을 선택하여 집어넣으면 등록됨

### 4. 소스코드 Nexus 연결 설정

### 소스코드에서 설정
- settings.xml, 및 pom.xml 수정

1. 기본 경로 (자동 인식)
- mvn deploy
- ~/.m2/settings.xml 의 파일을 읽음

2. 다른 경로에 두고 실행한다면
- mvn deploy -s /home/user/jks/workspace/nexus-test/settings.xml

3. pom.xml 수정
```
     <!-- Nexus Repository: dependency download source -->
     <repositories>
        <repository>
            <id>nexus-releases</id>
            <url>http://192.168.0.12:15706/repository/test-maven-group/</url>
        </repository>
    </repositories>

    <dependencies>
        <!-- BouncyCastle: download from Nexus -->
        <dependency>
            <groupId>org.bouncycastle</groupId>
            <artifactId>bcprov-jdk18on</artifactId>
            <version>1.78.1</version>
        </dependency>
    </dependencies>

```

4. settings.xml 수정
```
<settings>
    <!-- Maven Central을 Nexus로 대체 (인터넷 차단 시뮬레이션) 
    rm -rf ~/.m2/repository/org/bouncycastle
    mvn dependency:resolve -s /home/user/jks/workspace/nexus-test/settings.xml
    -->
    <mirrors>
        <mirror>
            <id>nexus</id>
            <mirrorOf>*</mirrorOf>
            <url>http://192.168.0.12:15706/repository/test-maven-group/</url>
        </mirror>
    </mirrors>

    <servers>
        <server>
            <id>nexus-releases</id>
            <username>admin</username>
            <password>qwer1234</password>
        </server>
        <server>
            <id>nexus-snapshots</id>
            <username>admin</username>
            <password>qwer1234</password>
        </server>
    </servers>
</settings>
```

### 참고
```
1단계: 외부망에서 라이브러리 파일 준비
Nexus에 수동으로 등록하려면 해당 라이브러리의 **실제 파일(.jar)**과 **메타데이터(.pom)**가 모두 필요합니다.

Maven Central 접속: https://repo1.maven.org/maven2/ 접속

경로 이동: org/bouncycastle/bcprov-jdk18on/1.78/ 경로로 이동

파일 다운로드: 아래 두 파일을 반드시 다운로드합니다.

bcprov-jdk18on-1.78.jar

bcprov-jdk18on-1.78.pom (의존성 정의 파일)

2단계: 폐쇄망 Nexus 설정 (Blob Store & Repository)
파일을 옮기기 전, Nexus 내부에 저장 공간을 먼저 생성합니다.

① Blob Store 생성 (데이터 창고)
경로: Admin(톱니바퀴) > Repository > Blob Stores

생성: Create blob store > Type: File

Name: internal-storage (자유롭게 입력)

설명: 실제 바이너리 파일이 하드 디스크의 어느 위치에 저장될지 정의하는 단계입니다.

② Hosted Repository 생성 (사설 저장소)
경로: Admin > Repository > Repositories

생성: Create repository > maven2 (hosted) 선택

주의: proxy가 아닌 hosted를 선택해야 폐쇄망에서 직접 파일을 가질 수 있습니다.

Name: internal-maven-release

Blob store: 위에서 만든 internal-storage 선택

Deployment policy: Allow redeploy (동일 버전 재업로드 허용)

3단계: 라이브러리 수동 업로드
외부망에서 가져온 파일을 폐쇄망 Nexus에 등록합니다.

메뉴 이동: 왼쪽 상단 Upload (박스 아이콘) 클릭

대상 선택: 위에서 만든 internal-maven-release 클릭

파일 등록:

Select file: bcprov-jdk18on-1.78.jar 선택

POM File 체크: Generate a POM file 체크를 해제하고, 다운로드한 bcprov-jdk18on-1.78.pom 파일을 선택합니다. (이게 훨씬 정확합니다.)

완료: Upload 버튼 클릭

4단계: 개발자 PC(pom.xml) 설정
이제 인터넷 없이 Nexus 서버만 바라보도록 프로젝트를 설정합니다.

Nexus URL 복사: Repositories 메뉴에서 만든 저장소를 클릭해 URL을 복사합니다.

pom.xml 수정:

XML
<repositories>
    <repository>
        <id>internal-nexus</id>
        <name>Internal Private Nexus</name>
        <url>http://[NEXUS_IP]:8081/repository/internal-maven-release/</url>
        <releases><enabled>true</enabled></releases>
        <snapshots><enabled>false</enabled></snapshots>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>org.bouncycastle</groupId>
        <artifactId>bcprov-jdk18on</artifactId>
        <version>1.78</version>
    </dependency>
</dependencies>
💡 추가 팁: 관리 포인트
일괄 업로드: 파일이 너무 많다면 UI보다는 curl 명령어나 mvn deploy:deploy-file 명령어를 스크립트로 짜서 업로드하는 것이 빠릅니다.

Group Repository: 만약 여러 개의 Hosted 리포지토리를 만들었다면, 이를 하나로 묶어주는 **maven2 (group)**을 만들어 개발자에게 배포하세요. URL 관리가 훨씬 쉬워집니다.

이 절차대로 진행하시다가 막히는 부분(예: 권한 에러, URL 접속 불가 등)이 있으면 바로 말씀해 주세요! 서포트해 드릴게요.
```