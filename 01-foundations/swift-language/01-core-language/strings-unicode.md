# Strings & Unicode / 문자열과 유니코드

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

문자열은 바이트 배열이 아니라 유니코드 텍스트다.

## 2. How It Works

`Character`는 확장 자소 클러스터를 표현한다. `String.Index`를 사용하며 `utf8`, `utf16`, `unicodeScalars`는 서로 다른 뷰다. 인덱스 이동 비용이 항상 O(1)은 아니다.

## 3. Minimal Example

```swift
let text = "e\u{301}👨‍👩‍👧"
print(text.count, text.utf8.count, text.utf16.count)
print(text[text.startIndex])
```

## 4. Experiment

한글 조합형/완성형, 가족 이모지의 count와 UTF-8 길이를 비교하고 NSRange 변환 시 주의할 점을 조사한다.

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
- [Regex & RegexBuilder / 정규 표현식](../08-standard-library-toolchain/regex.md)
- Previous: [Pattern Matching / 패턴 매칭](pattern-matching.md)
- Next: [Collections / 컬렉션](collections.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/StringsAndCharacters.html)

---

Status: Not started
