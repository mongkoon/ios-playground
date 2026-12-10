# Initialization & Deinitialization / 초기화와 해제

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

유효한 상태를 초기화 시점에 보장하고 자원 수명을 관리한다.

## 2. How It Works

클래스의 designated/convenience initializer는 위임 규칙과 2단계 초기화를 따른다. failable init은 실패 시 nil을 반환한다. required init은 상속 계층의 초기화 요구를 명시한다. 클래스 deinit은 인스턴스 해제 전 호출된다.

## 3. Minimal Example

```swift
struct Port {
    let number: Int
    init?(_ number: Int) {
        guard (1...65535).contains(number) else { return nil }
        self.number = number
    }
}
print(Port(80) != nil, Port(0) == nil)
```

## 4. Experiment

클래스 상속의 초기화 순서를 실험하고 ARC 해제 시점에 deinit 로그를 남긴다.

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
- [Inheritance & Dynamic Dispatch / 상속과 동적 디스패치](../03-type-modeling/inheritance.md)
- Previous: [Methods & Subscripts / 메서드와 서브스크립트](methods.md)
- Next: [Inheritance & Dynamic Dispatch / 상속과 동적 디스패치](inheritance.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/Initialization.html)

---

Status: Not started
