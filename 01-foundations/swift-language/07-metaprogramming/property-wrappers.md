# Property Wrappers / 프로퍼티 래퍼

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

프로퍼티 접근 및 저장 로직을 재사용한다.

## 2. How It Works

`@propertyWrapper`는 `wrappedValue`를 통해 접근 의미를 제공하고 `projectedValue`로 `$` 접근을 제공할 수 있다. backing storage와 초기화 규칙, 값 의미론에 주의한다.

## 3. Minimal Example

```swift
@propertyWrapper struct Clamped {
    private var value: Int
    init(wrappedValue: Int) { value = min(100, max(0, wrappedValue)) }
    var wrappedValue: Int {
        get { value }
        set { value = min(100, max(0, newValue)) }
    }
}
struct Score { @Clamped var points = 0 }
var score = Score(); score.points = 150
print(score.points)
```

## 4. Experiment

projectedValue를 추가해 유효성 상태를 노출하고 SwiftUI의 @State와 언어 기능을 구분한다.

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

- [Properties / 프로퍼티](../03-type-modeling/properties.md)
- [Macros / 매크로](../07-metaprogramming/macros.md)
- Next: [Result Builders / 결과 빌더](result-builders.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Properties.html)

---

Status: Not started
