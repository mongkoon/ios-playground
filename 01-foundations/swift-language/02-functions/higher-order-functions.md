# Higher-Order Functions / 고차 함수

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

변환·선택·축약을 조합해 데이터 흐름을 표현한다.

## 2. How It Works

`map`, `compactMap`, `flatMap`, `filter`, `reduce`는 표준 라이브러리 API다. eager 체이닝은 중간 컬렉션을 만들 수 있으며 `.lazy`는 평가 시점을 바꾼다. 가독성과 할당 비용을 함께 판단한다.

## 3. Minimal Example

```swift
let raw = ["1", "bad", "3"]
let result = raw.compactMap(Int.init)
    .filter { $0 % 2 == 1 }
    .reduce(0, +)
print(result)
```

## 4. Experiment

중간 결과가 필요한 경우와 lazy가 유리한 경우를 만들고 호출 횟수를 측정한다.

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

- [Sequence, Collection & Iterators / 순회 모델](../08-standard-library-toolchain/sequence-collection.md)
- [Closures & Capture / 클로저와 캡처](../02-functions/closures.md)
- Previous: [Closures & Capture / 클로저와 캡처](closures.md)
- Next: [Key Paths / 키 경로](key-paths.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/sequence)

---

Status: Not started
