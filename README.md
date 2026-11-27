# spring-project-template

Spring Boot + MySQL 개인 프로젝트를 시작할 때 쓰는 기본틀이다. 협업 규칙, 기록 방식, Claude Code 스킬, 로컬 DB 설정을 담았다. Spring 프로젝트 자체(`build.gradle.kts`, 소스 코드)는 들어 있지 않다.

## 들어 있는 것

| 위치 | 내용 |
|---|---|
| `CLAUDE.md` | Claude Code가 매번 읽는 요약 규칙과 작업 흐름. "프로젝트 정보" 절은 프로젝트마다 채운다 |
| `docs/CONVENTION.md` | 규칙 원문: 브랜치, 커밋, 이슈·PR, 시험, 기록, 코드와 설정 |
| `docs/decisions/` | 설계 결정 기록(ADR) 안내(`README.md`)와 양식(`TEMPLATE.md`) |
| `.claude/skills/` | `commit`, `pr`, `migration`, `session-summary`, `session-context`, `notion-summary` |
| `.claude/hooks/`, `.claude/settings.json` | ADR을 쓰기 전에 민감정보를 검사하는 훅 |
| `.github/` | 이슈 템플릿 5종, PR 템플릿, CI(`./gradlew test`) |
| `docker-compose.yml`, `.env.example` | 로컬 MySQL `8.4` |
| `src/main/resources/application.yaml` | DB 접속 정보를 환경변수로 받는 기본 설정 |
| `src/main/resources/db/migration/` | 빈 마이그레이션 폴더 |
| `.gitignore` | Spring Gradle 기본 항목, `.env`, 개인 Claude 설정 |

## 새 프로젝트에 적용하기

### 새 레포로 시작할 때

1. GitHub에서 이 레포의 **Use this template**으로 새 레포를 만들고 내려받는다.
2. [Spring Initializr](https://start.spring.io)로 프로젝트를 만들어 같은 폴더에 푼다. 의존성은 Spring Web, Validation, Spring Data JPA, Flyway, MySQL Driver, Lombok, DevTools, Testcontainers를 고른다. `application.yaml`과 `.gitignore`는 이 템플릿의 것을 남긴다.
3. 아래 "공통 마무리"를 한다.

### 이미 있는 프로젝트에 넣을 때

1. 이 레포의 파일을 프로젝트 루트에 복사한다. `README.md`는 복사하지 않는다.
2. `application.yaml`과 `.gitignore`가 이미 있으면 합친다.
3. 아래 "공통 마무리"를 한다.

### 공통 마무리

1. `CLAUDE.md`의 `<...>` 자리를 채운다(프로젝트 이름, 기술 버전, 패키지, 노션 페이지).
2. `application.yaml`의 `spring.application.name`과 `.env.example`의 DB 이름·계정을 프로젝트에 맞게 바꾼다.
3. 테스트의 Testcontainers MySQL을 `docker-compose.yml`과 같은 이미지(`mysql:8.4`), 문자셋(`utf8mb4`), 타임존으로 맞춘다.
4. Windows에서 프로젝트를 만들었으면 첫 커밋 전에 `git update-index --chmod=+x gradlew`를 실행한다. Windows에서는 `gradlew`에 실행 권한이 붙지 않아, Linux에서 도는 CI가 `Permission denied`로 실패한다.
5. `README.md`를 프로젝트 소개로 새로 쓴다.
6. 레포에 `dev` 브랜치를 만들어 GitHub 설정에서 기본 브랜치로 지정하고(`gh repo edit --default-branch dev`), 이슈 라벨을 만든다(템플릿으로 만든 레포에는 라벨이 복사되지 않는다).
   ```bash
   gh label create "type: feat" --color 0E8A16 --description "새 기능"
   gh label create "type: bug" --color D73A4A --description "버그 수정"
   gh label create "type: refactor" --color 1D76DB --description "리팩터링"
   gh label create "type: docs" --color 0075CA --description "문서"
   gh label create "type: chore" --color BFD4F2 --description "설정·기타"
   gh label create "type: test" --color FBCA04 --description "시험"
   gh label create "type: design" --color D4C5F9 --description "디자인"
   ```
7. ADR 민감정보 검사 훅에 쓰이는 `jq`가 설치돼 있는지 확인한다.
