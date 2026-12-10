# Inheritance & Dynamic Dispatch / 상속과 동적 디스패치

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

상속에 의한 다형성과 메서드 재정의를 이해한다.

## 2. How It Works

class는 단일 상속을 지원하며 `override`, `super`, `final`을 통해 재정의 계약을 명시한다. 동적 디스패치와 최적화 가능성은 호출 문맥 및 컴파일러에 따라 다르다. 조합이나 프로토콜이 더 적절한 경우를 구분한다.

## 3. Minimal Example

```swift
class Animal { func sound() -> String { "?" } }
final class Dog: Animal { override func sound() -> String { "woof" } }
let animal: Animal = Dog()
print(animal.sound())
```

## 4. Experiment

상속 기반 예제를 프로토콜과 composition으로 변경해 테스트 가능성과 결합도를 비교한다.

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

- [Protocols / 프로토콜](../04-abstraction/protocols.md)
- [Protocol Dispatch / 프로토콜 디스패치](../04-abstraction/protocol-dispatch.md)
- Previous: [Initialization & Deinitialization / 초기화와 해제](initialization.md)
- Next: [Optional Chaining / 옵셔널 체이닝](optional-chaining.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Inheritance.html)

---

Status: Not started
