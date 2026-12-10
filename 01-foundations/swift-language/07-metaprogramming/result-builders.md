# Result Builders / 결과 빌더

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

선언적 블록을 컴파일러 변환으로 하나의 결과로 조립한다.

## 2. How It Works

`@resultBuilder`의 buildBlock 및 선택적 buildEither/buildOptional/buildArray 등은 블록 구조를 변환한다. 모든 result builder가 모든 제어 구문을 지원하는 것은 아니다. SwiftUI ViewBuilder는 응용 사례다.

## 3. Minimal Example

```swift
@resultBuilder enum Lines {
    static func buildBlock(_ parts: String...) -> [String] { parts }
}
func make(@Lines _ content: () -> [String]) -> [String] { content() }
print(make { "A"; "B" })
```

## 4. Experiment

buildEither 및 buildOptional을 추가하고 if/else를 사용하는 DSL을 작성한다.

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
- [Macros / 매크로](../07-metaprogramming/macros.md)
- Previous: [Property Wrappers / 프로퍼티 래퍼](property-wrappers.md)
- Next: [Macros / 매크로](macros.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/AdvancedOperators.html)
- [Result builders — Swift Evolution SE-0289](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0289-result-builders.md)

---

Status: Not started
