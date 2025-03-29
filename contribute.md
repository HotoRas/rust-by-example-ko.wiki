# Rust by Example 번역하기
본 레포지트리는 [원본 Rust by Example][example-rs]에 연동되어 있지 않아, 수동으로 업데이트와 번역을 진행합니다.

## 원문 확인하기
모든 Rust by Example 문서는 [원본][example-rs]에서 보다시피 모두 Markdown 문서입니다.
이의 로컬판은 `src-en/` 디렉토리에 복제되어 있습니다. 새 버전은 여기로 가져오면 됩니다.

원문을 확인할 때에는 굳이 Markdown 문서를 확인할 필요는 없으나,
HTML로 컴파일된 파일만으로 확인이 어려운 마크업 문법이 활용되는 경우가 있으니
Markdown 문서를 직접 확인하는 것을 권장합니다.

## 번역하기
번역한 결과물은 `src/` 디렉토리에 넣어주시면 됩니다.

[Issues](https://github.com/rust-kr/rust-by-example-ko/issues)에 "OOO 파일을 작업하겠습니다"라고 올려주시고, 댓글로 진행상황을 공유해주세요.
작업 후에는 Pull Request를 통해 내용을 올려주시면 됩니다.

### 이 레포는 PR을 받나요?
네! 업스트림과 같은 방식으로 작업해서 올려주시면 확인 후 머지할 수 있도록 하겠습니다.

Discussions 탭에서 더 자연스러운 번역 방법론에 대해서 토론할 수도 있습니다.

### PR 팁
Issues에 올린 게시물 태그를 PR에 `closes` 레퍼런스로 작성해주시면, 해당 PR이 머지될 때 Issue도 같이 닫힙니다.
(예: `- closes #1`)

## 번역 방식
참여자가 늘어나면 더 논의 필요하겠습니다만, 일단 다음과 같은 원칙으로 번역하고 있습니다.
* 존댓말을 사용합니다.
* 읽기 쉬운 문장을 만듭니다.
* 업계에서 사용하는 용어는 원어를 그대로 씁니다. (코멘트, 가비지 컬렉션, 트레잇 등)
* 영어의 문법상 삽입된 대명사는 가급적 번역하지 않습니다. (우리는, 그는, 당신은 등)

그리고, 가급적 KIGO 의 스타일 가이드를 따르려 했습니다.
* https://www.facebook.com/groups/kigostyleguide/permalink/930262127127479/

스타일 가이드에는
* `It cancels the selected items on the online store.`를 번역할 때,  
  `온라인 상점에서 선택한 항목의 취소를 수행합니다.`보다는  
  `온라인 상점에서 선택 항목을 취소합니다.`로 한다

는 식으로 상세한 설명이 있습니다.

[example-rs]: https://github.com/rust-lang/rust-by-example