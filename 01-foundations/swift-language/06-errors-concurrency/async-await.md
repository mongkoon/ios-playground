# Async/Await & Continuations / 비동기 함수

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

중단 가능한 함수를 순차적인 코드 형태로 표현한다.

## 2. How It Works

`async`는 중단 가능성, `await`는 잠재적 중단 지점을 나타낸다. await는 항상 스레드를 바꾸거나 실제 중단한다는 보장이 없다. continuation을 이용해 콜백 API를 변환할 때 정확히 한 번 resume해야 한다.

## 3. Minimal Example

```swift
func legacy(_ completion: (Int) -> Void) { completion(42) }
func load() async -> Int {
    await withCheckedContinuation { continuation in
        legacy { continuation.resume(returning: $0) }
    }
}
print(await load())
```

## 4. Experiment

두 비동기 함수의 순차 await와 async let을 비교하고 continuation의 중복/누락 resume 문제를 조사한다.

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

- [Structured Concurrency & Cancellation / 구조적 동시성](../06-errors-concurrency/structured-concurrency.md)
- [Actors & Isolation / 액터와 격리](../06-errors-concurrency/actors.md)
- [AsyncSequence & AsyncStream / 비동기 시퀀스](../06-errors-concurrency/async-sequence.md)
- Previous: [Result & Failure Modeling / 결과 타입](result.md)
- Next: [Structured Concurrency & Cancellation / 구조적 동시성](structured-concurrency.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)

---

Status: Not started
