# Access Control & Modules / 접근 제어와 모듈

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

외부에 공개할 계약과 내부 구현을 분리한다.

## 2. How It Works

`private`, `fileprivate`, `internal`, `package`, `public`, `open`의 경계를 구분한다. `public`과 `open`은 모듈 외부 상속/재정의 가능성에서 다르다. setter의 가시성을 별도로 낮출 수 있다.

## 3. Minimal Example

```swift
public struct Counter {
    public private(set) var value = 0
    public init() {}
    public mutating func increment() { value += 1 }
}
var c = Counter(); c.increment(); print(c.value)
```

## 4. Experiment

두 SwiftPM 모듈에서 internal/public/package의 접근 가능 범위를 확인한다.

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

- [Modules, Compilation & SwiftPM / 모듈과 빌드](../08-standard-library-toolchain/modules-build.md)
- [API Design & Attributes / API 설계와 속성](../04-abstraction/api-design.md)
- Previous: [Variadic Generics / 매개변수 팩](parameter-packs.md)
- Next: [API Design & Attributes / API 설계와 속성](api-design.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/AccessControl.html)

---

Status: Not started
