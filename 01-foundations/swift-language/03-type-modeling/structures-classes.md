# Structures & Classes / 구조체와 클래스

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

도메인 요구에 맞춰 값 타입 또는 객체 정체성을 선택한다.

## 2. How It Works

두 타입 모두 프로퍼티와 메서드, 초기화, 확장, 프로토콜 채택을 지원한다. class는 상속과 참조 정체성, deinit을 지원한다. 일반적인 copyable struct는 상속하지 않으며 변경 메서드에 mutating이 필요하다.

## 3. Minimal Example

```swift
struct Counter {
    private(set) var count = 0
    mutating func increment() { count += 1 }
}
final class Session { let id: Int; init(id: Int) { self.id = id } }
var counter = Counter(); counter.increment()
print(counter.count, Session(id: 1).id)
```

## 4. Experiment

Counter를 class로 바꿔 호출부와 상태 공유 차이를 비교하고 actor가 필요한 조건을 정리한다.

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

- [Methods & Subscripts / 메서드와 서브스크립트](../03-type-modeling/methods.md)
- [Inheritance & Dynamic Dispatch / 상속과 동적 디스패치](../03-type-modeling/inheritance.md)
- [Actors & Isolation / 액터와 격리](../06-errors-concurrency/actors.md)
- Previous: [Value vs Reference Semantics / 값과 참조 의미론](value-reference-semantics.md)
- Next: [Enumerations & Associated Values / 열거형과 연관값](enumerations.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/ClassesAndStructures.html)

---

Status: Not started
