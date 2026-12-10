# Type Casting / 타입 캐스팅

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

런타임 타입 확인과 안전한 다운캐스팅을 구별한다.

## 2. How It Works

`is`는 타입 검사, `as?`는 실패 가능한 캐스팅, `as!`는 실패 시 트랩이 발생하는 강제 캐스팅이다. `Any`와 `AnyObject`는 서로 다른 타입 표현이다. 타입 캐스팅 남용은 모델 설계 문제일 수 있다.

## 3. Minimal Example

```swift
let values: [Any] = [1, "Swift", true]
for value in values {
    if let text = value as? String { print(text) }
}
```

## 4. Experiment

Any 배열을 associated value enum으로 바꾸고 컴파일 시점에 보장되는 조건을 비교한다.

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

- [Opaque & Existential Types / some과 any](../04-abstraction/opaque-existential.md)
- [Enumerations & Associated Values / 열거형과 연관값](../03-type-modeling/enumerations.md)
- Previous: [Optional Chaining / 옵셔널 체이닝](optional-chaining.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/TypeCasting.html)

---

Status: Not started
