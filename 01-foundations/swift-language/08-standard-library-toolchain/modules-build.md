# Modules, Compilation & SwiftPM / 모듈과 빌드

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

컴파일러, 언어 모드, 패키지 및 모듈의 관계를 이해한다.

## 2. How It Works

SwiftPM의 package/product/target은 배포 및 빌드 구조이며 언어 문법 자체와 구별된다. 도구체인 버전, swift-tools-version, Swift 언어 모드, SDK 및 배포 대상은 동일한 개념이 아니다. ABI 안정성과 module stability도 구별한다.

## 3. Minimal Example

```swift
#if swift(>=6.0)
print("Swift 6 language mode or later")
#else
print("Earlier language mode")
#endif
```

## 4. Experiment

`swift package init --type library`로 모듈 두 개를 만들고 `swift --version`, `swift build`, `swift test`를 기록한다.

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

- [Access Control & Modules / 접근 제어와 모듈](../04-abstraction/access-control.md)
- [Performance & Runtime / 성능과 런타임](../05-memory-safety/performance.md)
- [Macros / 매크로](../07-metaprogramming/macros.md)
- Previous: [Interoperability / Objective-C, C, C++ 연동](interoperability.md)
- Next: [Swift Evolution & Versioning / 언어 진화 추적](swift-evolution.md)

## 7. References

- [Official reference](https://www.swift.org/documentation/package-manager/)

---

Status: Not started
