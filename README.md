# workflow-and-file-structure

---

## 1. 환경 세팅 단계
- Android Studio 설치 (모바일 앱 중심)
- IntelliJ IDEA 설치 (공통 로직/서버 확장용)
- JDK 17 이상, Gradle 세팅
- Git + GitHub/GitLab 연동
- Android Studio에서 `Empty Activity` 프로젝트 초기화 후 디렉토리 구조 세팅

---

## 2. 기초 구현 단계
- `MainApplication.java` 작성 (앱 진입점)
- `LabActivity`, `CultActivity`, `SchoolActivity` 생성
- `AndroidManifest.xml`에 Activity 등록
- 기본 UI 레이아웃 (XML) 작성 → 버튼, 텍스트 위주 (디자인은 추후 개선)
- 스테이지 간 단순 전환 로직 구현

---

## 3. 핵심 로직 분리 단계
- **퍼즐 엔진 (`core/puzzle`)**: 퍼즐 규칙, 난이도, 정답 판별
- **스토리 플로우 (`core/narrative`)**: 연구실 → 교단 → 학원 진행 흐름, 선택지 분기
- **데이터 계층 (`data/repository`)**: Room DB, SharedPreferences 활용해 플레이어 진행 상태 관리

---

## 4. 기능 확장 단계
- UI 개선 (RecyclerView, Adapter, MotionLayout 등)
- 사운드/리소스 추가 (`assets/sounds/`, `assets/images/`)
- 게임 밸런스 조정 (난이도, 힌트 시스템)

---

## 5. 협업 및 관리 단계
- **Git 브랜치 전략**
  - `main`: 안정된 버전
  - `feature/*`: 기능 개발
  - `docs/*`: 문서 업데이트
- **문서화 (`docs/`)**
  - 기획서, 세부설계, 플레이 시퀀스 기록
  - 기능 추가 시 `README.md` 업데이트
- **테스트**
  - Emulator/실기기 테스트
  - JUnit으로 퍼즐 로직 단위 테스트

---

## 6. 변환 및 확장 단계
- Java → Kotlin 변환 (Android Studio 자동 변환 활용, 모듈 단위 점진적 변환)
- 서버 연동 고려 (Spring Boot API, 선택지 기록/멀티플레이 확장)
- 앱 서명 및 배포 (Google Play 또는 내부 테스트)

---

## ✅ 요약
- **1단계**: 환경 세팅 및 초기화  
- **2단계**: Activity & 레이아웃 기초 구축  
- **3단계**: 퍼즐/스토리/데이터 로직 분리  
- **4단계**: UI/사운드/밸런스 확장  
- **5단계**: 협업 관리 (Git, 문서화, 테스트)  
- **6단계**: Kotlin 변환 및 서버 확장  

---


## 1. 프로젝트 전체 구조

```
project-root/
 ├─ app/                         # 메인 안드로이드 앱 모듈
 │   ├─ src/main/
 │   │   ├─ java/com/team/project/
 │   │   │   ├─ MainApplication.java  # 앱 진입점
 │   │   │   ├─ ui/                   # UI 계층
 │   │   │   │   ├─ activity/         # 각 스테이지 Activity
 │   │   │   │   │   ├─ LabActivity.java        # 연구실
 │   │   │   │   │   ├─ CultActivity.java       # 교단
 │   │   │   │   │   └─ SchoolActivity.java     # 학원
 │   │   │   │   ├─ fragment/         # 화면 조각(Fragment)
 │   │   │   │   ├─ viewmodel/        # 화면별 상태 관리
 │   │   │   │   └─ adapter/          # RecyclerView, List Adapter 등
 │   │   │   ├─ core/                 # 공통 로직 계층
 │   │   │   │   ├─ puzzle/           # 퍼즐 로직 (공유 알고리즘)
 │   │   │   │   ├─ model/            # 데이터 모델 (퍼즐 상태, 플레이어 상태)
 │   │   │   │   └─ utils/            # 공통 유틸 (로그, 헬퍼 함수 등)
 │   │   │   └─ data/                 # 데이터 접근 계층
 │   │   │       ├─ repository/       # 데이터 소스 추상화
 │   │   │       └─ local/            # SharedPreferences, Room DB 등
 │   │   ├─ res/                      # 리소스
 │   │   │   ├─ layout/               # XML UI 레이아웃
 │   │   │   ├─ drawable/             # 이미지, 아이콘
 │   │   │   ├─ values/               # colors.xml, strings.xml, styles.xml
 │   │   │   └─ raw/                  # 퍼즐 관련 json/csv 등 데이터
 │   │   └─ AndroidManifest.xml
 │   └─ build.gradle
 │
 ├─ core/                            # (옵션) 순수 자바/코틀린 모듈
 │   ├─ src/main/java/com/team/core/
 │   │   ├─ puzzle/engine/           # 퍼즐 엔진 (게임 루프, 규칙 처리)
 │   │   ├─ narrative/               # 스토리 플로우 관리
 │   │   └─ utils/                   # 공통 라이브러리
 │   └─ build.gradle
 │
 ├─ docs/                            # 기획/설계 문서 (마크다운)
 │   ├─ 공모전_기획서.md
 │   ├─ 공모전_세부설계.md
 │   └─ 전체_플레이시퀀스.md
 │
 ├─ assets/                          # 사운드, 이미지 원본
 │   ├─ sounds/
 │   └─ images/
 │
 ├─ build.gradle (프로젝트 루트)
 └─ settings.gradle
```

---

## 2. 설계 포인트

- **스테이지 단위 Activity 분리**  
  연구실, 교단, 학원을 각각 `Activity`로 나눠 독립 개발 후 연결  

- **퍼즐 로직 분리 (`core/puzzle`)**  
  게임 규칙과 UI를 분리 → 유지보수 및 코틀린 변환에 용이  

- **스토리 플로우 관리 (`core/narrative`)**  
  스테이지 진행, 멀티 엔딩, 시퀀스 흐름을 통합 제어  

- **데이터 관리 계층화 (`data/repository`)**  
  로컬(Room, SharedPreferences)과 향후 서버 연동을 고려한 추상화  

- **문서화 (`docs/`)**  
  기획, 설계, 플레이 시퀀스를 항상 최신 상태로 기록  

---

## 3. 기대 효과

- **협업 효율성**: 스테이지 담당자가 독립적으로 개발 가능  
- **유지보수성**: UI와 로직 분리로 코드 관리 용이  
- **확장성**: 추후 코틀린 변환 및 서버 연동도 무리 없이 적용 가능  
- **문서 기반 협업**: 기획/설계 자료를 코드와 함께 관리하여 지식 격차 최소화  

---
