# Optional Chaining / 옵셔널 체이닝

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

선택적 값의 연쇄 접근을 단락 평가로 처리한다.

## 2. How It Works

`?.`는 중간 값이 nil이면 이후 접근을 수행하지 않는다. 결과는 일반적으로 옵셔널이며 여러 단계의 체이닝이 자동으로 옵셔널 층을 계속 추가하는 것은 아니다.

## 3. Minimal Example

```swift
struct Address { var city: String }
struct User { var address: Address? }
let user: User? = User(address: nil)
print(user?.address?.city ?? "Unknown")
```

## 4. Experiment

옵셔널 메서드 호출의 인자에 side effect를 넣어 nil 경로에서 평가되는지 확인한다.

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

- [Optionals / 옵셔널](../01-core-language/optionals.md)
- [Properties / 프로퍼티](../03-type-modeling/properties.md)
- Previous: [Inheritance & Dynamic Dispatch / 상속과 동적 디스패치](inheritance.md)
- Next: [Type Casting / 타입 캐스팅](casting.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/OptionalChaining.html)

---

Status: Not started
