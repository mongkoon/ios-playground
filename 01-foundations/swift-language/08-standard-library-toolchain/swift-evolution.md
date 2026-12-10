# Swift Evolution & Versioning / 언어 진화 추적

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

언어 변화와 도구체인별 기능 차이를 지속적으로 추적한다.

## 2. How It Works

제안의 accepted 상태와 실제 출시 버전은 다를 수 있다. Swift 6.4 릴리스와 Evolution 상태를 대조하고 upcoming feature 및 언어 모드 설정을 구분한다. 6.4의 Iterable 및 비복사 요소용 배열 등은 별도 실험 대상으로 추적한다.

## 3. Minimal Example

```swift
#if compiler(>=6.4)
print("Compiler supports Swift 6.4 baseline or later")
#else
print("Earlier compiler")
#endif
```

## 4. Experiment

Swift 6.4 신규 기능 하나를 골라 proposal, 릴리스 노트, 실제 도구체인 실행 결과를 함께 기록한다.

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

- [Ownership & Noncopyable Types / 소유권과 비복사 타입](../05-memory-safety/ownership.md)
- [Sequence, Collection & Iterators / 순회 모델](../08-standard-library-toolchain/sequence-collection.md)
- [Modules, Compilation & SwiftPM / 모듈과 빌드](../08-standard-library-toolchain/modules-build.md)
- Previous: [Modules, Compilation & SwiftPM / 모듈과 빌드](modules-build.md)

## 7. References

- [Official reference](https://www.swift.org/blog/swift-6.4-released/)

---

Status: Not started
