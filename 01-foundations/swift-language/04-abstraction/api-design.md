# API Design & Attributes / API 설계와 속성

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

호출부의 의미와 컴파일러가 검사할 계약을 명시한다.

## 2. How It Works

인자 레이블, 명확한 명명, 기본 인자 및 `@available`, `@discardableResult`, `@escaping` 등을 필요에 맞게 사용한다. `@available`과 `#available`은 배포 대상과 실행 환경 검사를 연결한다.

## 3. Minimal Example

```swift
@available(*, deprecated, message: "Use doubled(_:) instead")
func twice(_ x: Int) -> Int { x * 2 }
func doubled(_ x: Int) -> Int { x * 2 }
print(doubled(2))
```

## 4. Experiment

기존 Objective-C 스타일 메서드 하나를 Swift API Design Guidelines에 맞춰 다시 설계한다.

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
- [Access Control & Modules / 접근 제어와 모듈](../04-abstraction/access-control.md)
- [Interoperability / Objective-C, C, C++ 연동](../08-standard-library-toolchain/interoperability.md)
- Previous: [Access Control & Modules / 접근 제어와 모듈](access-control.md)

## 7. References

- [Official reference](https://www.swift.org/documentation/api-design-guidelines/)

---

Status: Not started
