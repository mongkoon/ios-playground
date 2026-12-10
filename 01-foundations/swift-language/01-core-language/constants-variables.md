# Constants & Variables / let과 var

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

불변성을 기본으로 하고 변경 가능성을 명시한다.

## 2. How It Works

`let`은 바인딩의 재할당을 금지한다. 값 타입의 `let`은 저장 프로퍼티 변경도 막지만, 클래스 인스턴스를 가리키는 `let`은 참조 자체만 고정한다. 모든 지역 변수는 사용 전 초기화되어야 한다.

## 3. Minimal Example

```swift
let name = "Swift"
var count = 0
count += 1
final class Box { var value = 0 }
let box = Box()
box.value = 1
print(name, count, box.value)
```

## 4. Experiment

`let box`에 새 Box를 대입하거나 `let` struct의 프로퍼티를 바꿔 보고 컴파일 오류 차이를 기록한다.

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

- [Value vs Reference Semantics / 값과 참조 의미론](../03-type-modeling/value-reference-semantics.md)
- [Initialization & Deinitialization / 초기화와 해제](../03-type-modeling/initialization.md)
- Next: [Static Typing & Type Inference / 정적 타입과 추론](type-system.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/TheBasics.html)

---

Status: Not started
