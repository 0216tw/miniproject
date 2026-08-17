# AGENTS.md

## 프로젝트 목적

이 프로젝트는 간단한 운동 기록 서비스를 만드는 Mini Project이다.

구현 대상은 다음 두 기능으로 제한한다.

1. 운동 기록 등록
2. 운동 기록 목록 조회

기능과 프로젝트 구조는 학습하기 쉽도록 최대한 단순하게 유지한다.

## 프로젝트 구조

```text
miniproject/
├─ front/    # Frontend 프로젝트
└─ back/     # Backend 프로젝트
```

## Frontend 기술

Frontend는 다음 기술을 사용한다.

- React
- Vite
- JavaScript

Frontend 프로젝트 위치:

```text
front/
```

React 진입점:

```text
front/src/main.jsx
```

첫 화면 컴포넌트:

```text
front/src/App.jsx
```

불필요한 상태 관리, 라우팅, UI 라이브러리를 추가하지 않는다.

## Backend 기술

Backend는 다음 기술을 사용한다.

- Java 21
- Spring Boot
- Gradle
- Oracle Database 21c
- MyBatis

Backend 프로젝트 위치:

```text
back/
```

Spring Boot 시작 클래스:

```text
back/src/main/java/com/example/exercise/ExerciseApplication.java
```

Backend 기본 포트는 `application.yml` 설정을 따른다.

## Backend 기본 구조

Backend는 다음 흐름을 기본 구조로 사용한다.

```text
Controller
  → Service
  → Mapper
  → Oracle Database
```

운동 기록 관련 코드는 다음 패키지 아래에 작성한다.

```text
back/src/main/java/com/example/exercise/exercise/
```

기본 파일 구성:

```text
exercise/
├─ ExerciseController.java
├─ ExerciseService.java
├─ ExerciseMapper.java
└─ Exercise.java
```

MyBatis SQL 파일은 다음 위치에 작성한다.

```text
back/src/main/resources/mapper/ExerciseMapper.xml
```

Oracle 테이블과 시퀀스 생성 SQL은 다음 위치에서 관리한다.

```text
database/schema.sql
```

기능이 늘어나기 전에는 불필요하게 패키지와 계층을 세분화하지 않는다.

## REST API 원칙

Frontend와 Backend는 REST API로 통신한다.

이번 프로젝트에서 필요한 API 범위는 다음과 같다.

- 운동 기록 등록
- 운동 기록 목록 조회

HTTP 메서드는 다음 원칙을 따른다.

- 등록: `POST`
- 목록 조회: `GET`

API 요청과 응답에는 JSON을 사용한다.

요구사항에 없는 수정, 삭제, 로그인 등의 API는 임의로 추가하지 않는다.

## Library 추가 원칙

현재 기능 구현에 꼭 필요한 Library만 추가한다.

다음과 같은 Library는 명확한 필요성이 생기기 전에는 추가하지 않는다.

- Redux, Zustand 등의 전역 상태 관리 Library
- React Router
- UI Framework
- 불필요한 유틸리티 Library
- 사용하지 않는 Spring Boot Starter
- Lombok
- Swagger/OpenAPI Library

새로운 Library를 추가할 때는 다음 내용을 먼저 설명한다.

1. Library가 필요한 이유
2. Library를 사용하지 않을 경우의 문제
3. 추가되는 설정 또는 코드
4. 대체 가능한 방법

## Secret 관리

Database 비밀번호, API Key, Token 등의 Secret을 코드에 직접 작성하지 않는다.

다음 파일에도 실제 Secret을 커밋하지 않는다.

- `application.yml`
- Java 소스 파일
- JavaScript 파일
- README
- SQL 파일

Secret은 환경 변수 또는 별도의 로컬 설정을 통해 전달한다.

예시:

```yaml
spring:
  datasource:
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

예제 설정이 필요하면 실제 값 대신 placeholder를 사용한다.

## 기존 파일 보호

기존 파일을 대량으로 삭제하거나 덮어쓰지 않는다.

파일을 삭제해야 한다면 먼저 다음 내용을 확인하고 설명한다.

1. 삭제 대상
2. 삭제 이유
3. 다른 코드에서 사용 중인지 여부
4. 복구 방법

사용자가 작성한 변경 사항과 이번 작업에 관계없는 파일은 유지한다.

## 변경 계획

다음과 같은 큰 변경을 시작하기 전에는 먼저 계획을 설명한다.

- 프로젝트 구조 변경
- 여러 파일을 동시에 수정하는 작업
- 새로운 Library 또는 Plugin 추가
- Database 구조 변경
- API 구조 변경
- 기존 파일 삭제 또는 이동
- Build 설정 변경

계획에는 다음 내용을 포함한다.

1. 변경 목적
2. 생성하거나 수정할 파일
3. 예상되는 실행 흐름
4. 검증 방법

## 구현 후 검증

구현 후에는 변경 범위에 맞는 Build 또는 테스트를 실행한다.

Frontend 기본 검증:

```powershell
cd front
npm.cmd run build
```

Backend 기본 검증:

```powershell
cd back
.\gradlew.bat build
```

실행 확인이 필요한 경우:

```powershell
# Frontend
cd front
npm.cmd run dev

# Backend
cd back
.\gradlew.bat bootRun
```

검증에 실패하면 실패 사실을 숨기지 않는다.

다음 내용을 함께 보고한다.

1. 실행한 명령어
2. 발생한 오류
3. 확인된 원인
4. 해결 여부
5. 아직 검증하지 못한 부분

Oracle Database가 필요한 기능은 Build 성공과 실제 Database 연동 성공을 구분해서 보고한다.

## 작업 완료 보고

작업 마지막에는 다음 내용을 정리한다.

1. 생성한 파일
2. 수정한 파일
3. 삭제한 파일
4. 각 파일의 변경 목적
5. 추가하거나 제거한 Library
6. 실행한 Build 또는 테스트 명령어
7. Build 및 테스트 결과
8. 실행하지 못했거나 확인하지 못한 항목

구현하지 않은 기능이나 검증하지 않은 결과를 완료된 것으로 보고하지 않는다.
