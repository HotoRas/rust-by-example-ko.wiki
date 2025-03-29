# The Book에는 있지만 예제에는 없어요!
여기에서는 [The Book]에는 있지만 [예제][Rust by Example]에는 없는 문법을 정리했습니다.
> 일반적으로 이는 최신 Rust RFC가 반영되지 않아 생기는 문제입니다.

모든 정리된 문법은 The Book의 번역과 같이 작성되었습니다.

## Never 타입은 절대("Never") 리턴하지 않습니다
> 원문: [The Book 20장 4절 고급 타입: The Never Type that Never Returns](https://docs.rust-lang.org/stable/book/ch20-04-advanced-types.html#the-never-type-that-never-returns)  
> 처음 코드화: Rust 2018 Nightly  
> 러스트에 안정화: Rust 2024  
> 불안정 기능 사용 매크로: `#![feature(never_type)]`
>
> 영향:
> - `continue`, `panic!` 등 상식적으로 리턴하지 않는 기본 함수와 매크로의 타입이 `()`에서 `!`으로 변경
> - `break`되지 않는 `loop`의 타입이 `()`에서 `!`으로 변경: 전체 타입은 `()`로 유지
> 
> 특성:
> - 다른 언어의 never는 최소한 포인터 자료형임에 비해 `!`의 크기는 `0usize`로, 어떤 데이터도 포함할 수 없음
> - 타입 `T` 또는 `!`를 가지는 변수, 함수 또는 매크로의 경우, 그 타입을 `T`로 간소화할 수 있음
> - 사용자 수준에서 nullptr나 never_type류의 타입을 선언할 필요가 없어짐

Rust에는 `!`라는 이름의, 안에 값이 *전혀* 없는 *빈 타입*으로 해석되는 특별한 타입이 있습니다.
우리는 이 타입이 절대로 리턴하지 않는 함수의 리턴 타입으로 선언되기 때문에 *never 타입*으로 부르려 합니다.
예를 들어,

```rust
    fn bar() -> ! {
        // --snip--
    }
```

위 코드는 "never를 리턴하는 함수 `bar`"로 읽습니다. 이렇게 never를 리턴하는 함수를 *발산 함수*라고 부릅니다.
타입 `!`에 대해 그 값을 정의할 수 없기 때문에, 함수 `bar` 또한 리턴할 수 없게 됩니다.

그런데 절대로 값을 가지지 않는 타입을 어떻게 활용할까요? guessing game의 코드 2-5를 기억하시나요?

```rust
    //on fn main(): on loop:
        let guess: u32 = match guess.trim().parse() { Ok(num) => num, Err(_) => continue, };
    //...
```
**코드 20-27: `continue`를 리턴하는 팔을 가진 `match`**

이번에는 몇몇 디테일은 생략했습니다.
Chapter 6의 "컨트롤 흐름 오퍼레이터 `match`" 섹션에서, `match`의 각 항목은 같은 타입을 가져야 한다고 했죠.
그래서 다음과 같은 코드는 작동하지 않습니다:

```rust,compile-error
    let guess = match guess.trim().parse() { Ok(_) => 5, Err(_) => "hello", };
```
여기서 `guess`의 타입은 integer*임과 동시에* string이어야 하고,
러스트에서는 `guess`가 하나의 타입만을 가져야 한다고 요구합니다.
그러면 `continue`는 데체 뭘 리턴하는 걸까요?
한쪽 팔에 `u32`를 리턴하면서 다른 팔이 `continue`인 친구가 어떻게 가능한 걸까요?

예상하셨겠지만, `continue`는 `!`를 리턴합니다.
이때 러스트에서는 `guess`의 타입을 확인할 때 양쪽 팔을 보고,
한 쪽(`Ok`)에서는 `u32`와 다른 한 쪽(`Err`)에는 `!`을 확인하게 됩니다.
`!`는 값을 가질 수 없기 때문에, 러스트는 `guess`의 타입을 `u32`로 확정합니다.

이 행위는 "타입 `!`의 표현식이 어떤 다른 타입이라도 될 수 있다"고 설명할 수 있습니다.
우리가 이 `match`의 팔 한 쪽을 `continue`로 할 수 있는 이유는 이가 값을 리턴하지 않기 때문이며,
대신에 컨트롤을 반복의 맨 처음으로 돌려놓기 때문에, `Err`일 때에는 `guess`에 값을 대입하지 않게 됩니다.

이 never 타입은 `panic!` 매크로에서도 유용합니다.
`Option<T>`의 값을 함수 `unwrap`으로 가져올 때 값 또는 패닉을 발생시키는 것을 기억하시나요:

```rust
impl<T> Option<T> {
    pub fn unwrap(self) -> T {
        match self {
            Some(val) => val,
            None => Panic!("called `Option::unwrap()` on a `None` value"),
        }
    }
}
```

이 코드에서, 위에서 다룬 `match`와 동일한 행위가 발생합니다:
러스트는 `val`이 타입 `T`을 가지고 또 `panic!`은 타입 `!`을 가진다고 확인하고,
전체 `match` 표현의 타입을 `T`로 확정합니다.
이 코드는 `panic!`이 값을 생성하지 않고 되려 프로그램 전체를 종료해버리기 때문에 작동합니다.
`None`에서, `unwrap`은 값을 리턴하지 않을 것이기에, 이 코드는 유효합니다.

타입 `!`을 가지는 마지막 예시는 `loop`입니다:

```rs
    print!("forever ");
    loop { print!("and ever "); }
```
여기서, 이 `loop`은 절대로 끝나지 않기 때문에, 이 표현의 값은 `!`입니다.
하지만 이는 `break`을 포함할 때에는 유효하지 않은데, break에 닿으면 이 반복이 종료될 것이기 때문입니다.

[The Book]: https://docs.rust-lang.org/stable/book
[Rust by Example]: https://docs.rust-lang.org/stable/rust-by-example