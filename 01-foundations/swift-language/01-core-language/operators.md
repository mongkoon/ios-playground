# Operators & Expressions / 연산자와 표현식

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

연산자와 표현식의 우선순위 및 안전성을 이해한다.

## 2. How It Works

표준 산술은 정수 오버플로를 검사한다. `&+` 등은 명시적으로 wrapping을 수행한다. `==`는 동등성, `===`는 클래스 참조 동일성이다. 사용자 정의 연산자는 precedence group을 고려해야 한다.

## 3. Minimal Example

```swift
let max = UInt8.max
let wrapped = max &+ 1
let range = 1..<4
print(wrapped, Array(range))
```

## 4. Experiment

`max + 1`과 `max &+ 1`의 차이를 별도 실행에서 관찰하고, `1...3`과 `1..<3`도 비교한다.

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

- [Custom Operators / 사용자 정의 연산자](../07-metaprogramming/advanced-operators.md)
- [Control Flow / 제어 흐름](../01-core-language/control-flow.md)
- Previous: [Optionals / 옵셔널](optionals.md)
- Next: [Control Flow / 제어 흐름](control-flow.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/BasicOperators.html)

---

Status: Not started
