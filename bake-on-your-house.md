# 한국어판으로 Rust by Example 읽기
Rust by Example은 [`mdbook`][mdbook]을 통해 작업, 배포되고 있습니다.
이에 따라 mdbook을 이용해 본 문서를 빌드하면 HTML 방식으로 읽으실 수 있습니다.

일반적으로 최신 작업판은 [본 레포지트리에서 빌드](https://rbe.hotoras.kr)해 제공하고 있으나,
본인이 작업한 문서를 읽고 싶을 때도 있고 렌더링 예제도 필요하기 때문에 별도로 설명합니다.

> 구버전을 읽고 싶으시다면 [이 곳](https://rust-kr.github.io/rust-by-example-ko)을 이용해주세요.

## 1. mdbook을 설치합니다
우선, [rustup]을 이용해 cargo를 설치해줍니다.
Rust의 공식 가이드를 따라 rustup을 설치, 이후 Rust 컴파일러와 cargo 패키지 매니저를 설치하면 됩니다.

cargo를 설치했다면, 새로 연 셸에 다음을 실행해 설치를 완료해줍시다.
```sh
$ cargo install mdbook
```

## 2. mdbook으로 한국어 RbE 읽기
모든 설치가 완료되었다면, 다음 명령어를 실행해줍시다.
```sh
$ mdbook serve
```

브라우저에서 <http://localhost:3000>에 접속하면 빌드된 Rust by Example을 읽을 수 있습니다.

[mdbook]: https://rust-lang.github.io/mdBook/cli/index.html
[rustup]: https://rust-lang.org/tools/install