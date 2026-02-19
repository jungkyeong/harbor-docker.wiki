
# nexus 사용법

## 개요
1. 외부망에서 라이브러리를 준비한 후, Nexus로 저장한 다음에 인터넷이 없는 환경에서 사용하기 위한 방법

## 절차
### 1. 외부망에서 라이브러리 파일 준비
- 아래의 페이지에 접속하여 jar과 pom 파일 다운로드
```
https://repo1.maven.org/maven2/
```

### 2. Nexus 저장소 생성
- Blob Store 생성
- Hosted Repository 생성

### 3. 라이브러리 수동 업로드
- 외부망에서 가져온 파일을 Nexus에 업로드

### 4. 소스코드 Nexus 연결 설정

### 대시보드 구성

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
            <url>http://192.168.0.12:15706/repository/maven-releases/</url>
        </repository>
        <repository>
            <id>nexus-snapshots</id>
            <url>http://192.168.0.12:15706/repository/maven-snapshots/</url>
            <snapshots><enabled>true</enabled></snapshots>
        </repository>
    </repositories>

    <!-- Nexus Repository: mvn deploy upload target -->
    <distributionManagement>
        <repository>
            <id>nexus-releases</id>
            <url>http://192.168.0.12:15706/repository/maven-releases/</url>
        </repository>
        <snapshotRepository>
            <id>nexus-snapshots</id>
            <url>http://192.168.0.12:15706/repository/maven-snapshots/</url>
        </snapshotRepository>
    </distributionManagement>

```