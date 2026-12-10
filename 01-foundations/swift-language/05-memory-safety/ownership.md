# Ownership & Noncopyable Types / 소유권과 비복사 타입

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

복사를 허용할지, 빌릴지, 소비할지를 타입과 API에 표현한다.

## 2. How It Works

`~Copyable`로 암시적인 Copyable 요구를 제거할 수 있다. `borrowing`은 소유권을 넘기지 않는 접근, `consuming`은 값을 소비하는 접근을 표시한다. 실제 복사/retain의 제거는 최적화와 호출 문맥에 따라 달라진다.

## 3. Minimal Example

```swift
struct Token: ~Copyable {
    let id: Int
}
func inspect(_ token: borrowing Token) { print(token.id) }
func finish(_ token: consuming Token) { print(token.id) }
func demo() {
    let token = Token(id: 1)
    inspect(token)
    finish(token)
    // inspect(token) // 소비 이후 사용 오류
}
demo()
```

## 4. Experiment

소비 이후 사용 주석을 해제하고, 복사 불가능한 파일 핸들 모델에 어떻게 적용할지 검토한다.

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

- [ARC & Object Lifetime / 참조 카운팅과 객체 수명](../05-memory-safety/arc.md)
- [Memory Safety & Exclusivity / 메모리 배타적 접근](../05-memory-safety/exclusivity.md)
- [Unsafe Memory & Pointers / 저수준 메모리](../05-memory-safety/unsafe-memory.md)
- Previous: [Memory Safety & Exclusivity / 메모리 배타적 접근](exclusivity.md)
- Next: [Unsafe Memory & Pointers / 저수준 메모리](unsafe-memory.md)

## 7. References

- [Official reference](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0390-noncopyable-structs-and-enums.md)

---

Status: Not started
