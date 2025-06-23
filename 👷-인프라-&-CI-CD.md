## System Architecture
<p align="center">
  <img src="https://github.com/user-attachments/assets/9ed7710a-8252-4acf-8201-bed073288747" alt="ixiu-system-architecture"/>
</p>
 
- 2개의 퍼블릭 서브넷에 걸쳐 Auto Scaling Group 구성. ALB와 조합

    - 부하 분산 및 장애 대비 구조로 가용성, 탄력성 확보

    - 인스턴스가 Auto Scaling에 의해 자동으로 증감되며 트래픽 변화에 유연히 대응

- CodeDeploy OneAtATime 배포 방식 채택

    - 한 인스턴스씩 순차적 배포. 무중단 배포 실현 및 사용자 영향 최소화

    - Github Actions와 연동을 통해 CD 파이프라인 구축. 자동 롤백 적용 통한 배포 안정성 향상

- Route 53, ACM을 통한 도메인 호스팅 및 HTTPS 적용

    - 도메인부터 HTTPS까지 AWS내 통합 관리. 운영 편의성과 보안 강화

    - ACM을 통한 인증서 자동 갱신 및 무중단 적용

    - 서비스 보안, 안정성 향상

- CloudWatch 대시보드를 통한 시스템 모니터링 및 대응

- Vercel을 통한 React App CI/CD

## CI
```yaml
name: ixi-U_CI

on: # 어떤 이벤트와 브랜치에서 트리거 될건지
  pull_request:
    branches: [ "main", "dev" ]
    paths-ignore:
      - 'README.md'

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write

jobs:
  build:
    runs-on: ubuntu-latest # 실행환경 지정

    # 실행 스텝 지정
    steps:
      - name: 코드 체크아웃
        uses: actions/checkout@v4

      - name: JDK 17 시작
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: application-dev.properties 파일 주입
        run: |
          touch src/main/resources/application-dev.properties
          echo "${{ secrets.APPLICATION_DEV_PROPERTIES }}" > src/main/resources/application-dev.properties

      - name: Gradle 권한 부여
        run: chmod +x ./gradlew

      - name: Gradle 빌드 실행
        run: ./gradlew clean build --stacktrace

      - name: PR에 코드 커버리지 측정 레포트 생성
        id: jacoco
        uses: madrapps/jacoco-report@v1.7.2
        with:
          paths: |
            ${{ github.workspace }}/**/build/reports/jacoco/test/jacocoTestReport.xml
          token: ${{ secrets.GITHUB_TOKEN }}
```

## CD
```yaml
name: ixi-U_CD

on:
  push:
    branches: ["main", "dev"]
    paths-ignore:
      - 'README.md'

permissions:
  id-token: write
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: 코드 체크아웃
        uses: actions/checkout@v4

      - name: JDK 17 시작
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: application-prod.properties 파일 주입
        run: |
          mkdir -p src/main/resources
          cat << 'EOF' > src/main/resources/application-prod.properties
          ${{ secrets.APPLICATION_PROD_PROPERTIES }}
          EOF

      - name: Gradle 권한 부여
        run: chmod +x ./gradlew

      - name: Gradle 빌드 실행
        run: ./gradlew clean build

      - name: fat jar만 복사하여 app.jar로 이름 변경
        run: |
          JAR_PATH=$(find build/libs -type f -name "*.jar" ! -name "*-plain.jar" | head -n 1)
          echo "복사할 jar: $JAR_PATH"
          cp "$JAR_PATH" app.jar

      - name: 배포 패키지 압축(zip)
        run: |
          zip -r app.zip app.jar appspec.yml scripts/

      - name: AWS 자격증명 설정
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_GITHUB_OIDC_ROLE }}
          aws-region: ap-northeast-2

      - name: S3에 배포 패키지 업로드
        run: |
          aws s3 cp app.zip s3://${{ secrets.BUCKET_NAME }}/app.zip

      - name: 어플리케이션 리비전 등록
        run: |
          aws deploy register-application-revision \
            --application-name ${{ secrets.CODEDEPLOY_APP_NAME }} \
            --s3-location bucket=${{ secrets.BUCKET_NAME }},bundleType=zip,key=app.zip \
            --region ap-northeast-2

      - name: 배포 수행
        run: |
          aws deploy create-deployment \
            --application-name ${{ secrets.CODEDEPLOY_APP_NAME }} \
            --deployment-group-name ${{ secrets.DEPLOYMENT_GROUP_NAME }} \
            --s3-location bucket=${{ secrets.BUCKET_NAME }},bundleType=zip,key=app.zip \
            --region ap-northeast-2 \
            --auto-rollback-configuration enabled=true,events=DEPLOYMENT_FAILURE
```

## Create API Doc
```yaml
name: create ixi-U api doc

on:
  push:
    branches: ["main", "dev"]
    paths-ignore:
      - 'README.md'

concurrency:
  group: github-pages
  cancel-in-progress: true

jobs:
  api-doc:
    permissions:
      pages: write
      id-token: write

    environment:
      name: github-pages

    runs-on: ubuntu-latest
    steps:
      - name: checkout
        uses: actions/checkout@v4

      - name: set up pages
        uses: actions/configure-pages@v5

      - name: set up jdk 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: build asciidoc
        run: ./gradlew asciidoctor

      - name: upload pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: './build/docs/asciidoc'

      - name: deploy to github pages
        id: deployment
        uses: actions/deploy-pages@v4
```