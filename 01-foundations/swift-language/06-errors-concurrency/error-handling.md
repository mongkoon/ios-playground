# Error Handling / 오류 처리

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

복구 가능한 실패를 throws로 표현한다.

## 2. How It Works

`throws`, `try`, `do/catch`, `rethrows`, `defer`의 계약을 구분한다. Swift의 오류 전달은 예외적인 제어 흐름이며 fatalError와 다르다. `throws(E)`는 Swift 6의 typed throws로 오류 타입을 제한한다.

## 3. Minimal Example

```swift
enum ParseError: Error { case invalid }
func parse(_ text: String) throws(ParseError) -> Int {
    guard let n = Int(text) else { throw .invalid }
    return n
}
do { print(try parse("x")) }
catch { print(error) }
```

## 4. Experiment

`try?`, `try!`, 명시적인 do/catch의 차이를 실패 입력으로 비교하고 defer의 실행 순서를 검증한다.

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

- [Result & Failure Modeling / 결과 타입](../06-errors-concurrency/result.md)
- [Async/Await & Continuations / 비동기 함수](../06-errors-concurrency/async-await.md)
- Next: [Result & Failure Modeling / 결과 타입](result.md)

## 7. References

- [Official reference](https://docs.swift.org/swift-book/LanguageGuide/ErrorHandling.html)

---

Status: Not started
