# Result & Failure Modeling / 결과 타입

[← Swift Language Foundations](../../README.md)

## 1. Core Idea

성공 또는 실패를 저장하거나 전달할 수 있는 값으로 모델링한다.

## 2. How It Works

`Result<Success, Failure>`는 성공과 실패를 표현하는 표준 enum이며 Failure는 Error를 채택한다. throwing 함수가 적합한 직접 호출과 Result가 적합한 저장·콜백 경계를 구분한다.

## 3. Minimal Example

```swift
enum LoadError: Error { case missing }
let result: Result<Int, LoadError> = .success(3)
let transformed = result.map { $0 * 2 }
print(try transformed.get())
```

## 4. Experiment

Result 기반 콜백을 async throws API로 바꾸고 호출부의 차이를 비교한다.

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

- [Error Handling / 오류 처리](../06-errors-concurrency/error-handling.md)
- [Async/Await & Continuations / 비동기 함수](../06-errors-concurrency/async-await.md)
- Previous: [Error Handling / 오류 처리](error-handling.md)
- Next: [Async/Await & Continuations / 비동기 함수](async-await.md)

## 7. References

- [Official reference](https://developer.apple.com/documentation/swift/result)

---

Status: Not started
