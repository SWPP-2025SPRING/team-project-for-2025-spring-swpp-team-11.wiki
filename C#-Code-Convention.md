# Naming Conventions

대상 | 예시 | 규칙
-- | -- | --
클래스, 인터페이스 | PlayerManager, IClickable | PascalCase
메서드 | MoveToPosition() | PascalCase
지역 변수 | playerName, speed | camelCase
필드 (private) | _health, _isRunning | _ + camelCase
상수 | MaxLives, DefaultColor | PascalCase
열거형 | enum Direction { Up, Down } | PascalCase
제네릭 타입 | T, TKey, TValue | 단문자 or PascalCase

Rider 를 쓰시는 것을 적극 권장 드립니다! (자동 formatting, convention 에 어긋날 경우 경고, 각종 도구들)