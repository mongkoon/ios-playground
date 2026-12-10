# Collections / 컬렉션

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

Array, Dictionary, Set은 값 의미론을 제공하는 표준 컨테이너다.

## 2. How It Works

배열은 순서가 있는 요소, 딕셔너리는 키-값, 집합은 고유 요소를 모델링한다. Dictionary와 Set의 키/요소는 Hashable이어야 한다. 순회 순서 보장 및 시간복잡도는 자료구조마다 다르다.

## 3. Minimal Example

```swift
let numbers = [1, 2, 2, 3]
let unique = Set(numbers)
var counts: [Int: Int] = [:]
for n in numbers { counts[n, default: 0] += 1 }
print(unique.count, counts[2] ?? 0)
```

## 4. Experiment

배열 검색과 Set.contains를 여러 데이터 크기에서 비교하고 hash 충돌 및 정렬 비용을 조사한다.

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
- [Copy-on-Write / 쓰기 시 복사](../05-memory-safety/copy-on-write.md)
- [Standard Protocols / 표준 프로토콜](../08-standard-library-toolchain/standard-protocols.md)
- Previous: [Strings & Unicode / 문자열과 유니코드](strings-unicode.md)
- Next: [Tuples & Compound Values / 튜플과 복합 값](tuples.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/CollectionTypes.html)

---

Status: Not started
