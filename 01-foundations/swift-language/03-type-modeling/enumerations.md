# Enumerations & Associated Values / 열거형과 연관값

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

유한한 상태와 상태별 데이터를 안전하게 모델링한다.

## 2. How It Works

raw value는 케이스에 고정된 값이고 associated value는 각 인스턴스의 데이터다. `indirect`는 재귀적 enum 정의를 가능하게 한다. 연관값은 잘못된 상태 조합을 타입 설계 단계에서 줄인다.

## 3. Minimal Example

```swift
enum LoadState {
    case idle, loading, loaded([String]), failed(String)
}
let state = LoadState.loaded(["Swift"])
if case let .loaded(items) = state { print(items) }
```

## 4. Experiment

별도 isLoading, data, error 프로퍼티로 만든 모델과 enum 모델의 가능한 잘못된 상태 수를 비교한다.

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
- [Error Handling / 오류 처리](../06-errors-concurrency/error-handling.md)
- Previous: [Structures & Classes / 구조체와 클래스](structures-classes.md)
- Next: [Properties / 프로퍼티](properties.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Enumerations.html)

---

Status: Not started
