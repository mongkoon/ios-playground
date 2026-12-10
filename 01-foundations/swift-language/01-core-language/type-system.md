# Static Typing & Type Inference / 정적 타입과 추론

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

컴파일러는 표현식과 문맥에서 타입을 추론하고 타입 오류를 실행 전에 발견한다.

## 2. How It Works

타입 추론은 동적 타이핑이 아니다. `Int`와 `Double`은 일반적으로 암시 변환되지 않으며, 리터럴은 문맥에 따라 다른 타입이 될 수 있다. 타입 별칭은 새 타입을 만들지 않는다. `Never`는 정상적으로 반환하지 않는 함수의 결과 타입으로 쓰인다.

## 3. Minimal Example

```swift
let integer = 42
let decimal: Double = 42
let sum = Double(integer) + decimal
typealias UserID = Int
let id: UserID = 1
print(sum, id)
```

## 4. Experiment

`integer + decimal`을 시도하고, `let x: Float = 42`의 리터럴 타입 결정과 비교한다.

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

- [Generics / 제네릭](../04-abstraction/generics.md)
- [Type Casting / 타입 캐스팅](../03-type-modeling/casting.md)
- Previous: [Constants & Variables / let과 var](constants-variables.md)
- Next: [Optionals / 옵셔널](optionals.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/TheBasics.html)

---

Status: Not started
