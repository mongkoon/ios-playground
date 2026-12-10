# Unsafe Memory & Pointers / 저수준 메모리

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

안전한 Swift에서 포인터 경계로 넘어갈 때 책임을 이해한다.

## 2. How It Works

UnsafePointer 계열은 주소와 수명, 정렬, 초기화, 접근 범위에 대한 보장을 개발자에게 맡긴다. `withUnsafeBufferPointer`에서 받은 포인터는 클로저 범위 밖으로 탈출시키지 않는다. Span 계열은 도구체인 지원 범위에서 안전한 뷰 대안이 된다.

## 3. Minimal Example

```swift
let values = [10, 20, 30]
let total = values.withUnsafeBufferPointer { buffer in
    buffer.reduce(0, +)
}
print(total)
```

## 4. Experiment

포인터를 저장하지 않고 C API에 전달하는 래퍼를 설계하고 Span/RawSpan의 lifetime 제약을 조사한다.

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

- [Ownership & Noncopyable Types / 소유권과 비복사 타입](../05-memory-safety/ownership.md)
- [Interoperability / Objective-C, C, C++ 연동](../08-standard-library-toolchain/interoperability.md)
- [Performance & Runtime / 성능과 런타임](../05-memory-safety/performance.md)
- Previous: [Ownership & Noncopyable Types / 소유권과 비복사 타입](ownership.md)
- Next: [Performance & Runtime / 성능과 런타임](performance.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/unsafebufferpointer)

---

Status: Not started
