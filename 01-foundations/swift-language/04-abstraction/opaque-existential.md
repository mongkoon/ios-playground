# Opaque & Existential Types / some과 any

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

구체 타입 은닉과 런타임 이질적 값 보관의 차이를 이해한다.

## 2. How It Works

반환 위치의 `some P`는 구현이 정한 하나의 숨은 구체 타입을 나타낸다. `any P`는 프로토콜을 채택하는 여러 구체 타입의 값을 보관할 수 있다. 매개변수의 `some P`는 익명 제네릭 매개변수에 해당한다.

## 3. Minimal Example

```swift
protocol Shape { var area: Int { get } }
struct Square: Shape { var area: Int { 4 } }
struct Circle: Shape { var area: Int { 3 } }
func makeShape() -> some Shape { Square() }
let shapes: [any Shape] = [makeShape(), Circle()]
print(shapes.map(\.area))
```

## 4. Experiment

`makeShape`에서 분기별로 서로 다른 타입을 반환해 오류를 확인하고 `any Shape` 반환과 비교한다.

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
- [Protocol Dispatch / 프로토콜 디스패치](../04-abstraction/protocol-dispatch.md)
- Previous: [Generics / 제네릭](generics.md)
- Next: [Variadic Generics / 매개변수 팩](parameter-packs.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/OpaqueTypes.html)

---

Status: Not started
