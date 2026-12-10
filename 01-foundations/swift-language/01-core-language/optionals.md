# Optionals / 옵셔널

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

값의 부재를 타입으로 표현한다.

## 2. How It Works

`Optional<Wrapped>`는 `.some`과 `.none`을 가진 열거형이다. `if let`, `guard let`, `??`, optional chaining을 통해 안전하게 처리한다. `!`는 nil에서 트랩을 일으키므로 불변 조건이 입증된 경우에만 고려한다.

## 3. Minimal Example

```swift
func greet(_ name: String?) -> String {
    guard let name else { return "Guest" }
    return "Hello, \(name)"
}
let name: String? = nil
print(greet(name), name ?? "Unknown")
```

## 4. Experiment

`String??`에 nil과 `.some(nil)`을 각각 넣고 두 상태를 `switch`로 구분한다.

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

- [Optional Chaining / 옵셔널 체이닝](../03-type-modeling/optional-chaining.md)
- [Pattern Matching / 패턴 매칭](../01-core-language/pattern-matching.md)
- [Enumerations & Associated Values / 열거형과 연관값](../03-type-modeling/enumerations.md)
- Previous: [Static Typing & Type Inference / 정적 타입과 추론](type-system.md)
- Next: [Operators & Expressions / 연산자와 표현식](operators.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/TheBasics.html)

---

Status: Not started
