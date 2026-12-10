# Pattern Matching / 패턴 매칭

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

값의 형태를 분해하며 조건을 동시에 검사한다.

## 2. How It Works

`switch`, `if case`, `for case`, `where`로 enum, 튜플, 옵셔널 등을 분해한다. 패턴은 단순 동등성 비교보다 더 풍부한 구조적 조건을 표현한다.

## 3. Minimal Example

```swift
enum Event { case tap(x: Int, y: Int), idle }
let event = Event.tap(x: 4, y: 8)
switch event {
case let .tap(x, y) where x > 0: print(x, y)
case .tap: print("other")
case .idle: break
}
```

## 4. Experiment

`[Int?]`에서 `for case let x? in values`로 nil이 아닌 값만 추출한다.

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

- [Enumerations & Associated Values / 열거형과 연관값](../03-type-modeling/enumerations.md)
- [Optionals / 옵셔널](../01-core-language/optionals.md)
- Previous: [Control Flow / 제어 흐름](control-flow.md)
- Next: [Strings & Unicode / 문자열과 유니코드](strings-unicode.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/ControlFlow.html)

---

Status: Not started
