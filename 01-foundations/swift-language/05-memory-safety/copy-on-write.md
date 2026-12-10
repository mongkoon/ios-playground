# Copy-on-Write / 쓰기 시 복사

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

값 의미론을 유지하면서 불필요한 저장소 복사를 줄인다.

## 2. How It Works

표준 Array 등은 저장소를 공유하다 변경 시 분리할 수 있다. 사용자 정의 CoW는 `isKnownUniquelyReferenced` 등을 이용한다. 저장소의 고유성 검사는 스레드 동기화를 대신하지 않는다.

## 3. Minimal Example

```swift
let a = [1, 2, 3]
var b = a
b.append(4)
print(a, b)
```

## 4. Experiment

class 저장소를 가진 struct를 직접 만들고 unique check 전후 값 격리 및 복사 비용을 비교한다.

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
- [Collections / 컬렉션](../01-core-language/collections.md)
- [Performance & Runtime / 성능과 런타임](../05-memory-safety/performance.md)
- Previous: [ARC & Object Lifetime / 참조 카운팅과 객체 수명](arc.md)
- Next: [Memory Safety & Exclusivity / 메모리 배타적 접근](exclusivity.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/ClassesAndStructures.html)

---

Status: Not started
