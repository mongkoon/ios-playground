# Variadic Generics / 매개변수 팩

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

서로 다른 타입의 가변 개수 입력을 정적으로 표현한다.

## 2. How It Works

`each`는 타입/값 팩, `repeat`는 팩 확장을 나타낸다. 동일 타입 가변 인자와 달리 이질적인 타입 관계를 보존한다. 팩 반복은 Swift 6부터 지원된다.

## 3. Minimal Example

```swift
func describe<each T>(_ values: repeat each T) {
    for value in repeat each values { print(value) }
}
describe(1, "Swift", true)
```

## 4. Experiment

이질적 입력을 `[Any]`로 받는 방식과 비교하고 팩의 타입 정보 보존 이점을 정리한다.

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

- [Generics / 제네릭](../04-abstraction/generics.md)
- Previous: [Opaque & Existential Types / some과 any](opaque-existential.md)
- Next: [Access Control & Modules / 접근 제어와 모듈](access-control.md)

## 7. References

- [Official reference](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0393-parameter-packs.md)

---

Status: Not started
