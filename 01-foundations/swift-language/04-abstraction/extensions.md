# Extensions / 확장

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

기존 타입을 상속하지 않고 기능과 채택을 추가한다.

## 2. How It Works

extension은 계산 프로퍼티, 메서드, nested type, 일부 initializer 및 프로토콜 채택을 추가할 수 있다. 기존 타입에 저장 프로퍼티를 직접 추가할 수 없다. 제네릭 타입에는 조건부 확장도 가능하다.

## 3. Minimal Example

```swift
extension Array where Element == Int {
    var total: Int { reduce(0, +) }
}
print([1, 2, 3].total)
```

## 4. Experiment

`Array where Element: Numeric`으로 일반화하고 외부 타입/외부 프로토콜의 retroactive conformance 위험을 조사한다.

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
- [Protocols / 프로토콜](../04-abstraction/protocols.md)
- Previous: [Protocols / 프로토콜](protocols.md)
- Next: [Protocol Dispatch / 프로토콜 디스패치](protocol-dispatch.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Extensions.html)

---

Status: Not started
