# ScaffoldPractice Project

이 프로젝트는 Jetpack Compose와 Material 3를 활용하여 안드로이드의 `Scaffold` 및 다양한 UI 구성 요소를 연습하고 구현하는 프로젝트입니다.

## 🚀 프로젝트 개요

- **목적**: Jetpack Compose의 `Scaffold` 레이아웃 및 최신 안드로이드 UI 라이브러리 활용 연습
- **주요 기술 스택**:
  - **Language**: Kotlin
  - **UI Framework**: Jetpack Compose (Material 3)
  - **DI**: Hilt (with KSP)
  - **Navigation**: Navigation Compose
  - **Extra Libraries**: [Cloudy](https://github.com/skydoves/cloudy) (Blur effects), [Landscapist](https://github.com/skydoves/landscapist) (Image loading)
- **SDK 설정**:
  - Compile SDK: 36
  - Min SDK: 30
  - Target SDK: 36
  - Java: 17

## 🛠 빌드 및 실행 (Building and Running)

프로젝트를 빌드하거나 실행하려면 다음 명령어를 사용하십시오:

- **프로젝트 빌드**:
  ```bash
  ./gradlew assembleDebug
  ```
- **유닛 테스트 실행**:
  ```bash
  ./gradlew test
  ```
- **안드로이드 기기/에뮬레이터에 설치**:
  ```bash
  ./gradlew installDebug
  ```
- **클린 빌드**:
  ```bash
  ./gradlew clean
  ```

## 🏗 프로젝트 구조 (Architecture)

- **`app/src/main/java/com/gyleedev/scaffoldpractice/`**:
  - `MainActivity.kt`: 애플리케이션의 진입점 및 주요 UI 구조 정의
  - `ui/theme/`: Material 3 디자인 시스템 및 테마 설정 (Color, Type, Theme)
- **`gradle/libs.versions.toml`**: 프로젝트의 모든 라이브러리 및 플러그인 버전을 중앙 관리하는 Version Catalog 파일

## 🎨 개발 컨벤션 (Development Conventions)

- **UI 구현**: 모든 UI는 Jetpack Compose를 사용하여 작성하며, Material 3 가이드라인을 준수합니다.
- **의존성 주입**: 새로운 클래스나 뷰모델 추가 시 Hilt를 사용하여 의존성을 주입합니다.
- **이미지 로딩**: 이미지 로딩이 필요한 경우 `landscapist-glide`를 우선적으로 사용합니다.
- **주석 규칙**:
  - 주석 작성 시 코드와 같은 줄(Inline comment) 작성을 금지합니다.
  - 관련 내용(변수, 함수, 클래스 등)의 바로 윗줄에 상세히 작성합니다.
- **언어**: 모든 대화 및 설명은 한국어로 진행하며, 상세히 기술합니다.

## 📝 TODO

- [ ] `MainActivity` 내 `Scaffold` 콘텐츠 구현
- [ ] Navigation 구조 설계 및 화면 추가
- [ ] Hilt를 활용한 ViewModel 및 데이터 레이어 구현
