# Closures & Capture / 클로저와 캡처

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

함수 동작과 주변 상태를 함께 전달할 수 있다.

## 2. How It Works

클로저는 외부 값을 캡처한다. 일반 캡처는 변수의 공유된 저장을 유지할 수 있고 캡처 리스트는 생성 시점의 값을 저장한다. `@escaping`은 함수 호출이 끝난 뒤에도 실행 가능한 클로저에 필요하다. `@autoclosure`는 표현식 평가를 지연한다.

## 3. Minimal Example

```swift
var value = 1
let live = { value }
let snapshot = { [value] in value }
value = 2
print(live(), snapshot())
```

## 4. Experiment

escaping 콜백을 클래스에 저장하고 강한 self 캡처와 `[weak self]`의 수명 차이를 확인한다.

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

- [ARC & Object Lifetime / 참조 카운팅과 객체 수명](../05-memory-safety/arc.md)
- [Higher-Order Functions / 고차 함수](../02-functions/higher-order-functions.md)
- [Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스](../06-errors-concurrency/sendable.md)
- Previous: [Functions / 함수](functions.md)
- Next: [Higher-Order Functions / 고차 함수](higher-order-functions.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Closures.html)

---

Status: Not started
