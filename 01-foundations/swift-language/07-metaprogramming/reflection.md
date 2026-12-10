# Reflection & Dynamic Features / 리플렉션과 동적 기능

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

런타임 구조 관찰과 컴파일 시 타입 추상화를 구별한다.

## 2. How It Works

`Mirror`는 값의 구조를 관찰하는 표준 API지만 범용적인 프로퍼티 수정 도구는 아니다. `@dynamicMemberLookup`과 `@dynamicCallable`은 컴파일러의 특별한 호출 변환을 제공한다.

## 3. Minimal Example

```swift
struct User { let id: Int; let name: String }
let mirror = Mirror(reflecting: User(id: 1, name: "Swift"))
for child in mirror.children { print(child.label ?? "?", child.value) }
```

## 4. Experiment

CustomReflectable을 채택해 표시를 변경하고 key path 방식과 타입 안전성을 비교한다.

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

- [Key Paths / 키 경로](../02-functions/key-paths.md)
- [Macros / 매크로](../07-metaprogramming/macros.md)
- [Type Casting / 타입 캐스팅](../03-type-modeling/casting.md)
- Previous: [Custom Operators / 사용자 정의 연산자](advanced-operators.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/mirror)

---

Status: Not started
