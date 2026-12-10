# Properties / 프로퍼티

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

저장·계산·관찰 프로퍼티의 역할을 구별한다.

## 2. How It Works

stored property는 상태를 보관하고 computed property는 접근 시 계산한다. `willSet`/`didSet`은 변경을 관찰한다. `lazy`는 최초 접근에 초기화하지만 동시 최초 접근의 안전성을 보장하지 않는다. `static`과 `class`는 타입 멤버에 사용된다.

## 3. Minimal Example

```swift
struct Temperature {
    var celsius: Double
    var fahrenheit: Double {
        get { celsius * 9 / 5 + 32 }
        set { celsius = (newValue - 32) * 5 / 9 }
    }
}
var t = Temperature(celsius: 0)
t.fahrenheit = 212
print(t.celsius)
```

## 4. Experiment

`didSet`으로 변경 횟수를 기록하고 computed property에 저장 공간이 없는 이유를 설명한다.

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
- [Key Paths / 키 경로](../02-functions/key-paths.md)
- Previous: [Enumerations & Associated Values / 열거형과 연관값](enumerations.md)
- Next: [Methods & Subscripts / 메서드와 서브스크립트](methods.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Properties.html)

---

Status: Not started
