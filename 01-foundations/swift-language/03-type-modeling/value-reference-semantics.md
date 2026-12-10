# Value vs Reference Semantics / 값과 참조 의미론

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

복사와 공유가 프로그램 상태에 주는 의미를 구별한다.

## 2. How It Works

struct와 enum은 값 타입, class는 참조 타입이다. 값 타입 내부에 참조 타입이 있으면 그 참조 대상은 공유될 수 있다. 값 의미론이 곧 항상 깊은 복사 또는 스택 할당이라는 뜻은 아니다.

## 3. Minimal Example

```swift
struct Point { var x = 0 }
final class Box { var x = 0 }
var a = Point(); var b = a
b.x = 9
let c = Box(); let d = c
d.x = 9
print(a.x, b.x, c.x, c === d)
```

## 4. Experiment

struct 안에 Box를 넣어 복사하고 내부 객체를 바꿔 shallow 공유를 확인한다.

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

- [Copy-on-Write / 쓰기 시 복사](../05-memory-safety/copy-on-write.md)
- [ARC & Object Lifetime / 참조 카운팅과 객체 수명](../05-memory-safety/arc.md)
- Next: [Structures & Classes / 구조체와 클래스](structures-classes.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/ClassesAndStructures.html)

---

Status: Not started
