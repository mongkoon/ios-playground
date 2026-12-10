# Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

격리 경계를 넘어가는 값과 클로저의 안전성을 표현한다.

## 2. How It Works

`Sendable`, `@Sendable`, `sending` 및 region-based isolation은 동시성 경계 안전성에 관여한다. `@unchecked Sendable`은 컴파일러 검증을 일부 우회하므로 동기화 불변식의 책임이 개발자에게 있다. Swift 6 모드와 기본 actor isolation 설정을 구분한다.

## 3. Minimal Example

```swift
struct Payload: Sendable { let value: Int }
func makeJob(_ payload: Payload) -> @Sendable () -> Int {
    { payload.value }
}
print(makeJob(Payload(value: 7))())
```

## 4. Experiment

가변 class를 캡처한 @Sendable 클로저를 Swift 6 모드에서 타입 검사하고 actor/불변 타입으로 수정한다.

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

- [Actors & Isolation / 액터와 격리](../06-errors-concurrency/actors.md)
- [Ownership & Noncopyable Types / 소유권과 비복사 타입](../05-memory-safety/ownership.md)
- [Memory Safety & Exclusivity / 메모리 배타적 접근](../05-memory-safety/exclusivity.md)
- Previous: [Actors & Isolation / 액터와 격리](actors.md)
- Next: [AsyncSequence & AsyncStream / 비동기 시퀀스](async-sequence.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)

---

Status: Not started
