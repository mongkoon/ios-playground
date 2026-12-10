# Structured Concurrency & Cancellation / 구조적 동시성

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

작업 수명과 취소를 스코프로 구조화한다.

## 2. How It Works

`async let`, task group의 자식 작업은 스코프를 벗어나기 전에 종료되어야 한다. `Task {}` 및 `Task.detached`는 비구조적 작업이다. 취소는 협력적이며 작업 코드가 취소 상태를 확인하거나 취소를 지원하는 API를 사용해야 한다.

## 3. Minimal Example

```swift
func compute(_ n: Int) async -> Int { n * n }
func total() async -> Int {
    async let a = compute(2)
    async let b = compute(3)
    return await a + b
}
print(await total())
```

## 4. Experiment

withThrowingTaskGroup으로 작업 여러 개를 실행하고 한 작업 실패 및 부모 취소 시 나머지 작업 동작을 확인한다.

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

- [Async/Await & Continuations / 비동기 함수](../06-errors-concurrency/async-await.md)
- [Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스](../06-errors-concurrency/sendable.md)
- [Actors & Isolation / 액터와 격리](../06-errors-concurrency/actors.md)
- Previous: [Async/Await & Continuations / 비동기 함수](async-await.md)
- Next: [Actors & Isolation / 액터와 격리](actors.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)

---

Status: Not started
