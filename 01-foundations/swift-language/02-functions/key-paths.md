# Key Paths / 키 경로

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

프로퍼티 접근을 타입이 있는 값으로 추상화한다.

## 2. How It Works

`KeyPath<Root, Value>`는 읽기, `WritableKeyPath`는 값 타입의 쓰기, `ReferenceWritableKeyPath`는 참조 기반 쓰기 경로를 표현한다. 문자열 기반 접근과 달리 컴파일러가 타입을 검사한다.

## 3. Minimal Example

```swift
struct User { var name: String }
let path = \User.name
var user = User(name: "A")
user[keyPath: path] = "B"
print(user[keyPath: path])
```

## 4. Experiment

`[User]`를 `map(\.name)`으로 변환하고 writable 경로와 읽기 전용 경로를 비교한다.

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
- [Generics / 제네릭](../04-abstraction/generics.md)
- Previous: [Higher-Order Functions / 고차 함수](higher-order-functions.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/keypath)

---

Status: Not started
