# Protocol Dispatch / 프로토콜 디스패치

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

요구사항과 extension 전용 메서드의 호출 차이를 이해한다.

## 2. How It Works

프로토콜 요구사항은 conformance witness를 통해 구현이 선택된다. extension에만 정의된 메서드는 프로토콜 타입 문맥에서 구체 타입의 동명 메서드로 자동 재정의되지 않는다.

## 3. Minimal Example

```swift
protocol P { func required() -> String }
extension P {
    func required() -> String { "default" }
    func extra() -> String { "extension" }
}
struct S: P {
    func required() -> String { "S" }
    func extra() -> String { "S" }
}
let p: any P = S()
print(p.required(), p.extra(), S().extra())
```

## 4. Experiment

`extra()`를 프로토콜 요구사항으로 옮기고 출력 변화를 설명한다.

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
- [Opaque & Existential Types / some과 any](../04-abstraction/opaque-existential.md)
- Previous: [Extensions / 확장](extensions.md)
- Next: [Generics / 제네릭](generics.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Protocols.html)

---

Status: Not started
