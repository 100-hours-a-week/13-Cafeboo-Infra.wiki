## ☕️ CI(지속적 통합) 파이프라인 구축 설계

---

### ✅ 필요성 (Why)

#### 🔹 평가자 관점
- 실무 수준의 CI/CD 도입 역량을 검증할 수 있음  
- 코드 변경 시 테스트 자동화로 품질을 사전에 확보  
- 팀 협업 시 코드 충돌, 빌드 실패 등을 빠르게 감지 → 신뢰성 있는 개발문화 정착  
- 린한 배포 흐름을 통해 DevOps 이해도를 드러냄  

#### 🔹 실무 관점
- 커피챗 서비스는 잦은 기능 추가 및 UI 개선이 반복되는 구조로, 코드 변경의 빈도가 높음  
- CI를 통해 커밋 또는 PR 발생 시 자동으로 빌드/테스트가 수행되어, 개발-테스트-배포 전환 시간을 단축  
- 서비스 규모가 확장될수록 사람 손이 닿기 힘든 부분을 자동 검증하는 체계가 필수  
- 결과적으로 빠른 기능 출시와 서비스 품질을 동시에 보장할 수 있는 기반 확보  

---

### 🛠️ 설계 과제

#### 🔸 CI 도구 선택 및 필요성

- **GitHub Actions** 선택  
  - GitHub와의 연동이 자연스럽고 설정이 간편함  
  - Open source 및 다양한 템플릿 활용 가능  
  - 작은 프로젝트에서 확장 가능한 구조 제공  

---

#### 🔸 CI 파이프라인 설계

##### - 트리거 조건 (Trigger Condition)

| 이벤트 | 설명 | 실행 내용 |
|--------|------|-----------|
| `pull_request` to `dev` | 개발자가 기능 브랜치에서 PR 생성 시 | CI: 빌드 및 테스트만 수행 (코드 품질 검증) |
| `push` to `dev` | 개발자가 dev에 바로 push한 경우 | CI: 빌드 및 테스트만 수행 (코드 품질 검증) |

##### - 정의 예시

<pre><code>on:
  push:
    branches:
      - dev
  pull_request:
    branches:
      - dev
</code></pre>

##### - 자동 수행 단계



1. 코드 Checkout  
2. 의존성 설치 (e.g. Gradle, NPM 등)  
3. 빌드 수행  
4. 테스트 자동 실행  
5. 빌드 결과 확인 및 PR 상태 반영  

![ChatGPT Image 2025년 4월 15일 오후 02_37_36](https://github.com/user-attachments/assets/f477fdb3-dcac-4c2a-a1eb-df3416fce1b7)


##### - 파이프라인 구성 명세

| 단계 | 설명 |
|------|------|
| `checkout` | GitHub 리포지토리 코드 가져오기 |
| `setup` | JDK, Node 등 환경 세팅 |
| `build` | 빌드 도구(Gradle/Maven/NPM 등) 실행 |
| `test` | 단위 테스트 실행 후 결과 수집 |
| `report` | 테스트 결과 GitHub PR에 코멘트 or 상태 표시 |

---

### ✅ 설정 및 스크립트 명세

#### 🔸 워크플로우 파일 위치


.github/workflows/ci.yml

#### 🔸 주요 환경 변수 및 GitHub Secrets

변수명 | 설명
-- | --
SERVER_HOST | GCP VM 외부 IP 주소
SERVER_SSH_KEY | SSH 개인 키
DEPLOY_SCRIPT_PATH | 배포 스크립트 경로 (서버 내)

### 📦 제출 항목

- [x] **CI 파이프라인 다이어그램**
    - 전체 흐름 시각화 (Trigger → Build → Test → Report)
- [x] **CI 설계 문서**
    - 도구 선정 이유, 트리거 조건, 단계별 명세
- [x] **설정 및 스크립트 명세**
    - `.github/workflows/main.yml` 워크플로우 파일 설명
    - 주요 스크립트, 환경 변수, 시크릿 키 명세 포함
