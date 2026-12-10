# Functions / 함수

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

인자 레이블과 반환 타입으로 호출부의 의도를 표현한다.

## 2. How It Works

함수는 일급 값이다. 기본 인자, 가변 인자, `inout`, 함수 타입, 중첩 함수 및 오버로드를 지원한다. `inout`은 호출 동안 배타적인 접근을 요구한다.

## 3. Minimal Example

```swift
func add(_ a: Int, to b: Int = 1) -> Int { a + b }
func increment(_ n: inout Int) { n += 1 }
var value = add(2, to: 3)
increment(&value)
let operation: (Int, Int) -> Int = add
print(value, operation(1, 2))
```

## 4. Experiment

외부 레이블을 제거하거나 바꿔 API 호출부의 읽기 쉬움을 비교하고 같은 변수의 중복 inout 전달을 조사한다.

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
- [Memory Safety & Exclusivity / 메모리 배타적 접근](../05-memory-safety/exclusivity.md)
- Next: [Closures & Capture / 클로저와 캡처](closures.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Functions.html)

---

Status: Not started
