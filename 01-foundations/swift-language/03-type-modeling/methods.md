# Methods & Subscripts / 메서드와 서브스크립트

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

타입에 동작 및 인덱스 접근을 정의한다.

## 2. How It Works

값 타입의 상태 변경 메서드에는 `mutating`을 사용한다. 서브스크립트는 읽기 또는 읽기/쓰기 인터페이스를 제공하며 타입 서브스크립트도 가능하다. 인덱스 범위 검사는 구현자의 책임이다.

## 3. Minimal Example

```swift
struct Grid {
    private var cells = [0, 0, 0, 0]
    subscript(row: Int, col: Int) -> Int {
        get { cells[row * 2 + col] }
        set { cells[row * 2 + col] = newValue }
    }
}
var grid = Grid(); grid[1, 0] = 7
print(grid[1, 0])
```

## 4. Experiment

범위를 벗어나는 row/col에 대해 안전한 별도 조회 메서드를 설계한다.

- [ ] 예제의 결과를 예측하고 실행했다.
- [ ] 실패 사례 또는 경계 조건을 재현했다.
- [ ] 실무에서 선택할 기준을 자신의 언어로 설명할 수 있다.

## 5. My Notes

- Toolchain / language mode:
- Prediction:
- Observed result:
- Trade-offs / iOS application:
- Follow-up questions:

## 6. Related Topics

- [Properties / 프로퍼티](../03-type-modeling/properties.md)
- [Structures & Classes / 구조체와 클래스](../03-type-modeling/structures-classes.md)
- Previous: [Properties / 프로퍼티](properties.md)
- Next: [Initialization & Deinitialization / 초기화와 해제](initialization.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Subscripts.html)

---

Status: Not started
