# Custom Operators / 사용자 정의 연산자

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

도메인 표현에 필요한 연산자를 정의하되 명확성을 유지한다.

## 2. How It Works

prefix/infix/postfix와 precedencegroup을 사용한다. 연산자 결합 및 우선순위는 파싱 규칙에 영향을 준다. 이름 있는 함수가 더 읽기 쉬운 경우에는 연산자 추가를 피한다.

## 3. Minimal Example

```swift
infix operator **: MultiplicationPrecedence
func ** (lhs: Int, rhs: Int) -> Int {
    precondition(rhs >= 0)
    return (0..<rhs).reduce(1) { result, _ in result * lhs }
}
print(2 ** 3)
```

## 4. Experiment

`2 ** 3 + 1`의 파싱 결과를 확인하고 우선순위 및 결합 방향이 다른 DSL을 설계한다.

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

- [Operators & Expressions / 연산자와 표현식](../01-core-language/operators.md)
- [API Design & Attributes / API 설계와 속성](../04-abstraction/api-design.md)
- Previous: [Macros / 매크로](macros.md)
- Next: [Reflection & Dynamic Features / 리플렉션과 동적 기능](reflection.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/AdvancedOperators.html)

---

Status: Not started
