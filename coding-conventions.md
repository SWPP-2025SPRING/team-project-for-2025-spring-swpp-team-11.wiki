## 📖 Table of Contents

- **C# Code Convention**  
  - [1. Naming Conventions](#1-naming-conventions)  

- **GitHub Commit Convention**  
  - [1. Branch Naming Conventions](#1-branch-naming-conventions)  
  - [2. Commit Naming Conventions](#2-commit-naming-conventions)  


---

## 🔹 C# Code Convention

### 1. Naming Conventions

| 대상                    | 예시                             | 규칙              |
| :---------------------- | :------------------------------- | :---------------- |
| 클래스, 인터페이스      | `PlayerManager`, `IClickable`    | PascalCase        |
| 메서드                  | `MoveToPosition()`               | PascalCase        |
| 지역 변수               | `playerName`, `speed`            | camelCase         |
| 필드 (private)          | `_health`, `_isRunning`          | `_` + camelCase   |
| 상수                    | `MaxLives`, `DefaultColor`       | PascalCase        |
| 열거형                  | `enum Direction { Up, Down }`    | PascalCase        |
| 제네릭 타입             | `T`, `TKey`, `TValue`            | 단문자 또는 PascalCase |

> ❗ **Rider** 사용을 적극 권장합니다!  
> - 자동 포맷팅  
> - 컨벤션 위반 시 경고  
> - 다양한 생산성 도구 제공  

---

## 🔹 GitHub Commit Convention

### 1. Branch Naming Conventions


```
<type>-<short-description> 
```

타입 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 리팩토링 (동작 변화 없음)
hotfix | 긴급 버그 수정

### 예시

```
feat-player-control
fix-button-hovering-bug-fix
refactor-title-ui
```

---

## 2. Commit naming conventions

```
<type>: <short-description> 
```

타입 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 리팩토링
chore | 빌드, 설정 등 코드 외 작업
style | 코드 포맷, 세미콜론 등 문법 변경

### 예시

```
feat: Player 애니메이션 추가
fix: 맵 전환 버그 수정
```

---

[🏠 Home으로 돌아가기](https://github.com/SWPP-2025SPRING/team-project-for-2025-spring-swpp-team-11/wiki)