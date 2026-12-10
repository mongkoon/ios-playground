# Performance & Runtime / 성능과 런타임

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

추상화 비용을 추측하지 않고 컴파일 결과와 측정으로 판단한다.

## 2. How It Works

ARC, heap allocation, dynamic dispatch, generic specialization, CoW 등의 비용은 최적화와 데이터에 따라 달라진다. `swiftc -O -emit-sil`과 Instruments 등으로 확인하고 Debug/Release를 구분한다.

## 3. Minimal Example

```swift
func sum<T: BinaryInteger>(_ values: [T]) -> T {
    values.reduce(0, +)
}
print(sum([1, 2, 3]))
```

## 4. Experiment

같은 프로그램을 `-Onone` 및 `-O`로 빌드하고 SIL의 retain/release, 특수화 및 실행시간을 비교한다.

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

- [Copy-on-Write / 쓰기 시 복사](../05-memory-safety/copy-on-write.md)
- [Generics / 제네릭](../04-abstraction/generics.md)
- [Protocol Dispatch / 프로토콜 디스패치](../04-abstraction/protocol-dispatch.md)
- Previous: [Unsafe Memory & Pointers / 저수준 메모리](unsafe-memory.md)

## 7. References

- [Official reference](https://www.swift.org/documentation/)

---

Status: Not started
