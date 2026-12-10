# Protocols / 프로토콜

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

구현과 분리된 타입 계약을 정의한다.

## 2. How It Works

프로토콜은 프로퍼티, 메서드, 초기화 및 associated type 요구사항을 정의할 수 있다. 여러 프로토콜을 채택하거나 합성할 수 있다. 요구사항과 extension에만 있는 멤버의 디스패치는 다를 수 있다.

## 3. Minimal Example

```swift
protocol Repository { func load() -> String }
struct MemoryRepository: Repository {
    func load() -> String { "cached" }
}
func render<R: Repository>(_ repo: R) { print(repo.load()) }
render(MemoryRepository())
```

## 4. Experiment

네트워크 저장소 대신 메모리 저장소를 주입할 수 있도록 기존 iOS 기능의 의존성을 추상화한다.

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
- [Protocol Dispatch / 프로토콜 디스패치](../04-abstraction/protocol-dispatch.md)
- [Opaque & Existential Types / some과 any](../04-abstraction/opaque-existential.md)
- Next: [Extensions / 확장](extensions.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Protocols.html)

---

Status: Not started
