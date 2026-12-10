# Tuples & Compound Values / 튜플과 복합 값

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

여러 값을 하나의 구조적 타입으로 묶어 전달한다.

## 2. How It Works

튜플은 각 위치의 타입과 선택적인 레이블로 구성된다. 분해 할당과 패턴 매칭에 활용할 수 있다. 장기적인 도메인 계약이나 명시적 프로토콜 채택이 필요하면 명명된 struct를 고려한다.

## 3. Minimal Example

```swift
func bounds(_ a: Int, _ b: Int) -> (min: Int, max: Int) {
    (min(a, b), max(a, b))
}
let (lower, upper) = bounds(7, 2)
print(lower, upper)
```

## 4. Experiment

튜플 반환을 명명된 struct로 변경하고 API의 확장성과 표현력을 비교한다.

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

- [Pattern Matching / 패턴 매칭](../01-core-language/pattern-matching.md)
- [Structures & Classes / 구조체와 클래스](../03-type-modeling/structures-classes.md)
- Previous: [Collections / 컬렉션](collections.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/TheBasics.html)

---

Status: Not started
