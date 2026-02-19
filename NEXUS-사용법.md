
# nexus 사용법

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