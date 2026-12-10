# Regex & RegexBuilder / 정규 표현식

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

문자열 패턴 매칭을 타입 있는 정규식 API로 표현한다.

## 2. How It Works

Swift Regex는 리터럴 또는 RegexBuilder를 이용해 패턴과 캡처를 구성할 수 있다. 정적 패턴의 캡처 타입을 추론할 수 있다. 정규식 매칭과 Unicode 의미를 함께 고려한다.

## 3. Minimal Example

```swift
import RegexBuilder
let regex = Regex { OneOrMore(.digit) }
let match = "id=123".firstMatch(of: regex)
print(match?.output ?? "")
```

## 4. Experiment

캡처를 추가해 숫자 부분을 Int로 변환하고 한글 및 Unicode 숫자에서 동작을 확인한다.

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

- [Strings & Unicode / 문자열과 유니코드](../01-core-language/strings-unicode.md)
- [Pattern Matching / 패턴 매칭](../01-core-language/pattern-matching.md)
- Previous: [Sequence, Collection & Iterators / 순회 모델](sequence-collection.md)
- Next: [Interoperability / Objective-C, C, C++ 연동](interoperability.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/regexbuilder)

---

Status: Not started
