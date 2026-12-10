# Actors & Isolation / 액터와 격리

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

공유 가변 상태의 접근을 격리한다.

## 2. How It Works

actor의 격리된 상태는 해당 격리 문맥에서 접근한다. `@MainActor`는 전역 액터 격리다. actor는 await 중 재진입 가능하므로 await 전의 상태가 재개 후 그대로라는 가정을 피해야 한다.

## 3. Minimal Example

```swift
actor Counter {
    private var value = 0
    func increment() { value += 1 }
    func snapshot() -> Int { value }
}
func demo() async -> Int {
    let counter = Counter()
    await counter.increment()
    return await counter.snapshot()
}
print(await demo())
```

## 4. Experiment

actor 메서드 내부에 await를 추가해 재진입으로 불변식이 깨지는 시나리오를 재현한다.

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

- [Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스](../06-errors-concurrency/sendable.md)
- [Structured Concurrency & Cancellation / 구조적 동시성](../06-errors-concurrency/structured-concurrency.md)
- Previous: [Structured Concurrency & Cancellation / 구조적 동시성](structured-concurrency.md)
- Next: [Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스](sendable.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)

---

Status: Not started
