# Interoperability / Objective-C, C, C++ 연동

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

Swift와 외부 언어의 ABI 및 타입 경계를 이해한다.

## 2. How It Works

Objective-C 상호운용은 지원 플랫폼 및 표현 가능한 타입에 제한이 있다. C 포인터/정수 타입과 Swift 타입 매핑, C++ interop 설정 및 수명 규칙을 확인한다. Swift 6.4는 C++ std::span과의 연동을 확장했다.

## 3. Minimal Example

```swift
#if canImport(Darwin)
import Darwin
#elseif canImport(Glibc)
import Glibc
#endif
let size = "Swift".withCString { strlen($0) }
print(size)
```

## 4. Experiment

macOS에서 @objc 노출과 Swift-only 타입의 차이를 검증하고 C 함수 래퍼의 포인터 수명을 점검한다.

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

- [Unsafe Memory & Pointers / 저수준 메모리](../05-memory-safety/unsafe-memory.md)
- [API Design & Attributes / API 설계와 속성](../04-abstraction/api-design.md)
- [Modules, Compilation & SwiftPM / 모듈과 빌드](../08-standard-library-toolchain/modules-build.md)
- Previous: [Regex & RegexBuilder / 정규 표현식](regex.md)
- Next: [Modules, Compilation & SwiftPM / 모듈과 빌드](modules-build.md)

## 7. References

- [Official reference](https://www.swift.org/documentation/cxx-interop/)

---

Status: Not started
