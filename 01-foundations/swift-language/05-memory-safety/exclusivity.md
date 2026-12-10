# Memory Safety & Exclusivity / 메모리 배타적 접근

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

한 저장 위치에 대한 겹치는 접근의 충돌을 방지한다.

## 2. How It Works

쓰기 접근은 다른 겹치는 접근과 충돌할 수 있다. `inout`은 호출 동안 지속되는 접근이며 컴파일 또는 런타임 검사가 발생할 수 있다. 동시성의 데이터 레이스 검사와는 다른 규칙이다.

## 3. Minimal Example

```swift
func exchange(_ a: inout Int, _ b: inout Int) { swap(&a, &b) }
var x = 1; var y = 2
exchange(&x, &y)
print(x, y)
// exchange(&x, &x) // 의도적인 컴파일 오류
```

## 4. Experiment

주석을 해제해 오류를 확인하고 접근 위치를 독립 저장소로 분리하는 해결책을 설명한다.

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

- [Functions / 함수](../02-functions/functions.md)
- [Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스](../06-errors-concurrency/sendable.md)
- [Ownership & Noncopyable Types / 소유권과 비복사 타입](../05-memory-safety/ownership.md)
- Previous: [Copy-on-Write / 쓰기 시 복사](copy-on-write.md)
- Next: [Ownership & Noncopyable Types / 소유권과 비복사 타입](ownership.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/MemorySafety.html)

---

Status: Not started
