# Sequence, Collection & Iterators / 순회 모델

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

순회 가능성과 반복 가능한 인덱스 접근 계약을 구분한다.

## 2. How It Works

Sequence는 요소 순회를 제공하지만 여러 번 반복할 수 있음을 보장하지 않는다. Collection은 인덱스와 다중 순회 계약을 제공한다. BidirectionalCollection과 RandomAccessCollection은 추가 능력과 복잡도 요구를 명시한다.

## 3. Minimal Example

```swift
let items = [10, 20, 30]
var iterator = items.makeIterator()
print(iterator.next() ?? -1)
print(items[items.startIndex])
```

## 4. Experiment

사용자 정의 Sequence와 IteratorProtocol을 구현하고 single-pass 예제를 만든다.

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

- [Collections / 컬렉션](../01-core-language/collections.md)
- [Higher-Order Functions / 고차 함수](../02-functions/higher-order-functions.md)
- [Strings & Unicode / 문자열과 유니코드](../01-core-language/strings-unicode.md)
- Previous: [Standard Protocols / 표준 프로토콜](standard-protocols.md)
- Next: [Regex & RegexBuilder / 정규 표현식](regex.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/collection)

---

Status: Not started
