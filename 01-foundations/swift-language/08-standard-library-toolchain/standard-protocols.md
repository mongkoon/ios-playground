# Standard Protocols / 표준 프로토콜

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

표준 라이브러리의 공통 타입 계약을 활용한다.

## 2. How It Works

Equatable, Hashable, Comparable은 비교/해싱 계약을 제공하고 Codable은 Encodable과 Decodable의 합성이다. 자동 합성은 타입 구조 및 요구조건에 따라 달라진다. Hashable은 동등한 값에 일관된 해시 계약을 요구한다.

## 3. Minimal Example

```swift
struct User: Hashable, Codable { let id: Int; let name: String }
let users: Set<User> = [User(id: 1, name: "A"), User(id: 1, name: "A")]
print(users.count)
```

## 4. Experiment

id만 동등성 기준으로 삼는 타입을 만들고 hash(into:)도 같은 계약을 따르게 구현한다.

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
- [Protocols / 프로토콜](../04-abstraction/protocols.md)
- Next: [Sequence, Collection & Iterators / 순회 모델](sequence-collection.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/hashable)

---

Status: Not started
