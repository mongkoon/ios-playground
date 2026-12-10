# Swift Language Foundations

> Swift 언어의 전체 지도를 만들고, 개별 특성을 실험하며 내재화하는 학습 인덱스입니다.

**기준:** Swift 6.4 공식 언어 문서 (2026-12-10). 개별 기능은 도구체인·언어 모드·플랫폼에 따라 지원 범위가 다를 수 있습니다.

## Study Workflow

각 링크는 독립적인 Markdown 문서로 연결됩니다. 완료 표시를 하기 전에 아래 네 단계를 수행합니다.

1. 개념과 사용 이유를 자신의 언어로 설명한다.
2. 예제의 출력과 컴파일 결과를 먼저 예측한 뒤 검증한다.
3. 실험 과제의 변형 또는 실패 사례를 재현한다.
4. 실무 적용 조건·한계·관찰 결과를 해당 문서에 기록한다.

## Running Examples

각 `swift` 코드 블록은 별개의 `example.swift` 파일에 복사합니다. 다른 예제와 합치면 동일한 이름의 타입 등이 충돌할 수 있습니다.

```bash
swift --version
swiftc -swift-version 6 example.swift -o /tmp/swift-foundation-example
/tmp/swift-foundation-example
```

Xcode Playground에서도 실행할 수 있지만, 일부 동시성 예제는 CLI 또는 SwiftPM 실행 타깃을 권장합니다. 실험 과제는 직접 구현하며, 의도적인 오류 예제는 별도로 검증합니다.

## Language Map

체크박스는 학습 완료 상태이며, 문서 생성 여부가 아닙니다.

### Core Language — 기본 언어 모델

Swift의 정적 타입 시스템과 제어 흐름을 이해한다.

- [ ] [Constants & Variables / let과 var](swift-language/01-core-language/constants-variables.md) — 불변성을 기본으로 하고 변경 가능성을 명시한다.
- [ ] [Static Typing & Type Inference / 정적 타입과 추론](swift-language/01-core-language/type-system.md) — 컴파일러는 표현식과 문맥에서 타입을 추론하고 타입 오류를 실행 전에 발견한다.
- [ ] [Optionals / 옵셔널](swift-language/01-core-language/optionals.md) — 값의 부재를 타입으로 표현한다.
- [ ] [Operators & Expressions / 연산자와 표현식](swift-language/01-core-language/operators.md) — 연산자와 표현식의 우선순위 및 안전성을 이해한다.
- [ ] [Control Flow / 제어 흐름](swift-language/01-core-language/control-flow.md) — 분기와 반복을 명확한 범위 및 종료 조건으로 표현한다.
- [ ] [Pattern Matching / 패턴 매칭](swift-language/01-core-language/pattern-matching.md) — 값의 형태를 분해하며 조건을 동시에 검사한다.
- [ ] [Strings & Unicode / 문자열과 유니코드](swift-language/01-core-language/strings-unicode.md) — 문자열은 바이트 배열이 아니라 유니코드 텍스트다.
- [ ] [Collections / 컬렉션](swift-language/01-core-language/collections.md) — Array, Dictionary, Set은 값 의미론을 제공하는 표준 컨테이너다.
- [ ] [Tuples & Compound Values / 튜플과 복합 값](swift-language/01-core-language/tuples.md) — 여러 값을 하나의 구조적 타입으로 묶어 전달한다.

### Functions & Functional Programming — 함수와 함수형 표현

함수를 값으로 다루고 데이터 변환 및 API 설계를 익힌다.

- [ ] [Functions / 함수](swift-language/02-functions/functions.md) — 인자 레이블과 반환 타입으로 호출부의 의도를 표현한다.
- [ ] [Closures & Capture / 클로저와 캡처](swift-language/02-functions/closures.md) — 함수 동작과 주변 상태를 함께 전달할 수 있다.
- [ ] [Higher-Order Functions / 고차 함수](swift-language/02-functions/higher-order-functions.md) — 변환·선택·축약을 조합해 데이터 흐름을 표현한다.
- [ ] [Key Paths / 키 경로](swift-language/02-functions/key-paths.md) — 프로퍼티 접근을 타입이 있는 값으로 추상화한다.

### Type Modeling — 타입 모델링

데이터의 의미와 상태, 동작을 타입으로 표현한다.

- [ ] [Value vs Reference Semantics / 값과 참조 의미론](swift-language/03-type-modeling/value-reference-semantics.md) — 복사와 공유가 프로그램 상태에 주는 의미를 구별한다.
- [ ] [Structures & Classes / 구조체와 클래스](swift-language/03-type-modeling/structures-classes.md) — 도메인 요구에 맞춰 값 타입 또는 객체 정체성을 선택한다.
- [ ] [Enumerations & Associated Values / 열거형과 연관값](swift-language/03-type-modeling/enumerations.md) — 유한한 상태와 상태별 데이터를 안전하게 모델링한다.
- [ ] [Properties / 프로퍼티](swift-language/03-type-modeling/properties.md) — 저장·계산·관찰 프로퍼티의 역할을 구별한다.
- [ ] [Methods & Subscripts / 메서드와 서브스크립트](swift-language/03-type-modeling/methods.md) — 타입에 동작 및 인덱스 접근을 정의한다.
- [ ] [Initialization & Deinitialization / 초기화와 해제](swift-language/03-type-modeling/initialization.md) — 유효한 상태를 초기화 시점에 보장하고 자원 수명을 관리한다.
- [ ] [Inheritance & Dynamic Dispatch / 상속과 동적 디스패치](swift-language/03-type-modeling/inheritance.md) — 상속에 의한 다형성과 메서드 재정의를 이해한다.
- [ ] [Optional Chaining / 옵셔널 체이닝](swift-language/03-type-modeling/optional-chaining.md) — 선택적 값의 연쇄 접근을 단락 평가로 처리한다.
- [ ] [Type Casting / 타입 캐스팅](swift-language/03-type-modeling/casting.md) — 런타임 타입 확인과 안전한 다운캐스팅을 구별한다.

### Abstraction & API Design — 추상화와 API 설계

프로토콜, 제네릭, 접근 제어를 통해 확장 가능한 인터페이스를 설계한다.

- [ ] [Protocols / 프로토콜](swift-language/04-abstraction/protocols.md) — 구현과 분리된 타입 계약을 정의한다.
- [ ] [Extensions / 확장](swift-language/04-abstraction/extensions.md) — 기존 타입을 상속하지 않고 기능과 채택을 추가한다.
- [ ] [Protocol Dispatch / 프로토콜 디스패치](swift-language/04-abstraction/protocol-dispatch.md) — 요구사항과 extension 전용 메서드의 호출 차이를 이해한다.
- [ ] [Generics / 제네릭](swift-language/04-abstraction/generics.md) — 타입 관계를 유지하며 여러 타입에 적용 가능한 코드를 작성한다.
- [ ] [Opaque & Existential Types / some과 any](swift-language/04-abstraction/opaque-existential.md) — 구체 타입 은닉과 런타임 이질적 값 보관의 차이를 이해한다.
- [ ] [Variadic Generics / 매개변수 팩](swift-language/04-abstraction/parameter-packs.md) — 서로 다른 타입의 가변 개수 입력을 정적으로 표현한다.
- [ ] [Access Control & Modules / 접근 제어와 모듈](swift-language/04-abstraction/access-control.md) — 외부에 공개할 계약과 내부 구현을 분리한다.
- [ ] [API Design & Attributes / API 설계와 속성](swift-language/04-abstraction/api-design.md) — 호출부의 의미와 컴파일러가 검사할 계약을 명시한다.

### Memory, Ownership & Performance — 메모리와 성능

ARC, 배타적 접근, 복사 최적화, 최신 소유권 모델을 연결한다.

- [ ] [ARC & Object Lifetime / 참조 카운팅과 객체 수명](swift-language/05-memory-safety/arc.md) — 강한 참조와 객체 수명, 순환 참조의 관계를 이해한다.
- [ ] [Copy-on-Write / 쓰기 시 복사](swift-language/05-memory-safety/copy-on-write.md) — 값 의미론을 유지하면서 불필요한 저장소 복사를 줄인다.
- [ ] [Memory Safety & Exclusivity / 메모리 배타적 접근](swift-language/05-memory-safety/exclusivity.md) — 한 저장 위치에 대한 겹치는 접근의 충돌을 방지한다.
- [ ] [Ownership & Noncopyable Types / 소유권과 비복사 타입](swift-language/05-memory-safety/ownership.md) — 복사를 허용할지, 빌릴지, 소비할지를 타입과 API에 표현한다.
- [ ] [Unsafe Memory & Pointers / 저수준 메모리](swift-language/05-memory-safety/unsafe-memory.md) — 안전한 Swift에서 포인터 경계로 넘어갈 때 책임을 이해한다.
- [ ] [Performance & Runtime / 성능과 런타임](swift-language/05-memory-safety/performance.md) — 추상화 비용을 추측하지 않고 컴파일 결과와 측정으로 판단한다.

### Errors & Concurrency — 오류 처리와 동시성

실패, 비동기 작업, 격리와 작업 수명을 언어 차원에서 모델링한다.

- [ ] [Error Handling / 오류 처리](swift-language/06-errors-concurrency/error-handling.md) — 복구 가능한 실패를 throws로 표현한다.
- [ ] [Result & Failure Modeling / 결과 타입](swift-language/06-errors-concurrency/result.md) — 성공 또는 실패를 저장하거나 전달할 수 있는 값으로 모델링한다.
- [ ] [Async/Await & Continuations / 비동기 함수](swift-language/06-errors-concurrency/async-await.md) — 중단 가능한 함수를 순차적인 코드 형태로 표현한다.
- [ ] [Structured Concurrency & Cancellation / 구조적 동시성](swift-language/06-errors-concurrency/structured-concurrency.md) — 작업 수명과 취소를 스코프로 구조화한다.
- [ ] [Actors & Isolation / 액터와 격리](swift-language/06-errors-concurrency/actors.md) — 공유 가변 상태의 접근을 격리한다.
- [ ] [Sendable & Data-Race Safety / 전송 가능성과 데이터 레이스](swift-language/06-errors-concurrency/sendable.md) — 격리 경계를 넘어가는 값과 클로저의 안전성을 표현한다.
- [ ] [AsyncSequence & AsyncStream / 비동기 시퀀스](swift-language/06-errors-concurrency/async-sequence.md) — 시간에 따라 도착하는 값을 비동기 반복으로 소비한다.

### Metaprogramming & Advanced Syntax — 메타프로그래밍

컴파일러가 제공하는 선언적 추상화 및 코드 생성 기법을 이해한다.

- [ ] [Property Wrappers / 프로퍼티 래퍼](swift-language/07-metaprogramming/property-wrappers.md) — 프로퍼티 접근 및 저장 로직을 재사용한다.
- [ ] [Result Builders / 결과 빌더](swift-language/07-metaprogramming/result-builders.md) — 선언적 블록을 컴파일러 변환으로 하나의 결과로 조립한다.
- [ ] [Macros / 매크로](swift-language/07-metaprogramming/macros.md) — 컴파일 시 구문 기반으로 코드를 확장한다.
- [ ] [Custom Operators / 사용자 정의 연산자](swift-language/07-metaprogramming/advanced-operators.md) — 도메인 표현에 필요한 연산자를 정의하되 명확성을 유지한다.
- [ ] [Reflection & Dynamic Features / 리플렉션과 동적 기능](swift-language/07-metaprogramming/reflection.md) — 런타임 구조 관찰과 컴파일 시 타입 추상화를 구별한다.

### Standard Library & Toolchain — 표준 라이브러리와 도구체인

언어와 생태계의 경계를 이해하고 실제 프로젝트에 연결한다.

- [ ] [Standard Protocols / 표준 프로토콜](swift-language/08-standard-library-toolchain/standard-protocols.md) — 표준 라이브러리의 공통 타입 계약을 활용한다.
- [ ] [Sequence, Collection & Iterators / 순회 모델](swift-language/08-standard-library-toolchain/sequence-collection.md) — 순회 가능성과 반복 가능한 인덱스 접근 계약을 구분한다.
- [ ] [Regex & RegexBuilder / 정규 표현식](swift-language/08-standard-library-toolchain/regex.md) — 문자열 패턴 매칭을 타입 있는 정규식 API로 표현한다.
- [ ] [Interoperability / Objective-C, C, C++ 연동](swift-language/08-standard-library-toolchain/interoperability.md) — Swift와 외부 언어의 ABI 및 타입 경계를 이해한다.
- [ ] [Modules, Compilation & SwiftPM / 모듈과 빌드](swift-language/08-standard-library-toolchain/modules-build.md) — 컴파일러, 언어 모드, 패키지 및 모듈의 관계를 이해한다.
- [ ] [Swift Evolution & Versioning / 언어 진화 추적](swift-language/08-standard-library-toolchain/swift-evolution.md) — 언어 변화와 도구체인별 기능 차이를 지속적으로 추적한다.

## Existing iOS Foundations

아래는 기존 저장소의 실행 모델 관련 자료입니다. 이 패키지에서는 변경하지 않습니다.

- [Threads](threads/)
- [GCD](gcd/)
- [Operation Queue](operation-queue/)
- [RunLoop](runloop/)

언어 수준 비동기 기능은 이 인덱스에서 소개하고, 심화 프로젝트는 기존 [Swift Concurrency](../04-swift-concurrency/)에서 확장합니다. RxSwift, Combine, SwiftUI, Architecture, Testing은 각각 기존 상위 폴더에서 다룹니다.

## References

- [The Swift Programming Language](https://docs.swift.org/latest/documentation/the-swift-programming-language/aboutswift/)
- [Swift 6.4 Release](https://www.swift.org/blog/swift-6.4-released/)
- [Swift Evolution](https://www.swift.org/swift-evolution/)
- [API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)

이 지도는 주요 언어 기능과 핵심 표준 라이브러리 개념을 대상으로 합니다. 모든 API, 컴파일러 플래그, Evolution 제안을 열거하는 사전은 아닙니다.
