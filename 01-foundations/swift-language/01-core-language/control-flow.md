# Control Flow / 제어 흐름

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

분기와 반복을 명확한 범위 및 종료 조건으로 표현한다.

## 2. How It Works

`switch`는 모든 경우를 처리해야 하며 기본적으로 fallthrough하지 않는다. `guard`의 else는 현재 범위를 벗어나야 한다. `if`와 `switch`는 조건을 만족하는 형태에서 값 표현식으로도 사용 가능하다.

## 3. Minimal Example

```swift
func classify(_ n: Int) -> String {
    guard n >= 0 else { return "negative" }
    return switch n {
    case 0: "zero"
    case 1...9: "digit"
    default: "large"
    }
}
print(classify(3))
```

## 4. Experiment

`default`를 삭제해 exhaustiveness 오류를 확인하고 `guard`를 중첩 if로 바꿔 가독성을 비교한다.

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

- [Pattern Matching / 패턴 매칭](../01-core-language/pattern-matching.md)
- [Error Handling / 오류 처리](../06-errors-concurrency/error-handling.md)
- Previous: [Operators & Expressions / 연산자와 표현식](operators.md)
- Next: [Pattern Matching / 패턴 매칭](pattern-matching.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/ControlFlow.html)

---

Status: Not started
