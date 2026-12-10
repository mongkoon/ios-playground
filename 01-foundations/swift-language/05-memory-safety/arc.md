# ARC & Object Lifetime / 참조 카운팅과 객체 수명

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

강한 참조와 객체 수명, 순환 참조의 관계를 이해한다.

## 2. How It Works

강한 참조는 클래스 인스턴스의 수명을 유지한다. `weak`은 대상 해제 시 nil이 되며, 안전한 `unowned`는 해제된 객체 접근 시 트랩한다. closure capture와 delegate 설계에서 순환 참조를 주의한다.

## 3. Minimal Example

```swift
final class Owner {
    var callback: (() -> Void)?
    func configure() { callback = { [weak self] in print(self != nil) } }
    deinit { print("deinit") }
}
var owner: Owner? = Owner()
owner?.configure(); owner = nil
```

## 4. Experiment

weak 캡처를 강한 self 캡처로 바꿔 deinit이 호출되는지 확인한다.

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

- [Closures & Capture / 클로저와 캡처](../02-functions/closures.md)
- [Value vs Reference Semantics / 값과 참조 의미론](../03-type-modeling/value-reference-semantics.md)
- [Ownership & Noncopyable Types / 소유권과 비복사 타입](../05-memory-safety/ownership.md)
- Next: [Copy-on-Write / 쓰기 시 복사](copy-on-write.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/AutomaticReferenceCounting.html)

---

Status: Not started
