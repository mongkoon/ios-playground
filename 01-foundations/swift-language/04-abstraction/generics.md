# Generics / 제네릭

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

타입 관계를 유지하며 여러 타입에 적용 가능한 코드를 작성한다.

## 2. How It Works

타입 매개변수와 `where` 절로 요구사항을 표현한다. associated type은 프로토콜 채택 타입에 관련된 타입을 정의한다. 제네릭 특수화는 최적화에 따라 달라지며 항상 발생한다고 가정하면 안 된다.

## 3. Minimal Example

```swift
func maximum<T: Comparable>(_ a: T, _ b: T) -> T {
    a > b ? a : b
}
struct Pair<T> { let first: T; let second: T }
print(maximum(3, 5), Pair(first: "A", second: "B"))
```

## 4. Experiment

제네릭 Repository에 associated type을 추가하고 where 절로 두 저장소의 모델 타입이 같음을 제한한다.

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
- [Variadic Generics / 매개변수 팩](../04-abstraction/parameter-packs.md)
- Previous: [Protocol Dispatch / 프로토콜 디스패치](protocol-dispatch.md)
- Next: [Opaque & Existential Types / some과 any](opaque-existential.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Generics.html)

---

Status: Not started
