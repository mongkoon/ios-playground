# Macros / 매크로

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

컴파일 시 구문 기반으로 코드를 확장한다.

## 2. How It Works

freestanding macro는 `#` 형태, attached macro는 `@` 형태로 사용된다. 매크로는 구문을 기반으로 추가 코드를 생성하며 확장 후 타입 검사도 수행된다. 일반적인 런타임 reflection과는 다르다.

## 3. Minimal Example

```swift
import Foundation
struct Item { let price: Int }
let expensive = #Predicate<Item> { $0.price > 100 }
print(try expensive.evaluate(Item(price: 150)))
// #Predicate는 Foundation이 제공하는 freestanding expression macro다.
```

## 4. Experiment

SwiftPM macro 템플릿으로 freestanding expression macro 하나를 만든 뒤 확장 결과와 진단 테스트를 작성한다.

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

- [Property Wrappers / 프로퍼티 래퍼](../07-metaprogramming/property-wrappers.md)
- [Result Builders / 결과 빌더](../07-metaprogramming/result-builders.md)
- [Modules, Compilation & SwiftPM / 모듈과 빌드](../08-standard-library-toolchain/modules-build.md)
- Previous: [Result Builders / 결과 빌더](result-builders.md)
- Next: [Custom Operators / 사용자 정의 연산자](advanced-operators.md)

## 7. References

- [Official reference](https://docs.swift.org/latest/documentation/the-swift-programming-language/macros/)
- [Swift macros documentation](https://www.swift.org/documentation/)

---

Status: Not started
