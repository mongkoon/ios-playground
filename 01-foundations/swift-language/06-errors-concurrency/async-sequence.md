# AsyncSequence & AsyncStream / 비동기 시퀀스

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

시간에 따라 도착하는 값을 비동기 반복으로 소비한다.

## 2. How It Works

`for await`는 AsyncSequence에서 요소를 비동기적으로 소비한다. `AsyncStream`은 생산자-소비자 브리지이며 buffering policy와 종료 처리에 주의한다. Combine Publisher와 달리 별도의 수요 제어 모델을 동일하게 가정하면 안 된다.

## 3. Minimal Example

```swift
func values() -> AsyncStream<Int> {
    AsyncStream { continuation in
        continuation.yield(1)
        continuation.yield(2)
        continuation.finish()
    }
}
func consume() async {
    for await value in values() { print(value) }
}
await consume()
```

## 4. Experiment

bufferingNewest(1)로 느린 소비자를 구현하고 종료 및 onTermination 처리 방식을 확인한다.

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
- [Structured Concurrency & Cancellation / 구조적 동시성](../06-errors-concurrency/structured-concurrency.md)
- Previous: [Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스](sendable.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/asyncsequence)

---

Status: Not started
