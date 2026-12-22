---
name: lore-source
description: 사람이 알려 준 대화, 문서, 회의 자료 같은 원본을 정제해 lore 소스 노트로 등록한다. 설계 단계에서 "이 요청과 관련된 대화나 자료가 있나요?"에 자료가 있다는 답을 받았을 때 쓴다.
metadata:
  lore-hash: d09f3df9d7c8bb717cde55abccf8f08c92e834fbd3fdc122ebdeb8333bd1eb84
---

# lore 소스 노트 정제

결정에 영향을 준 내용만 뽑아 소스 노트로 남깁니다. 레포에는 정제한 소스 노트만 둡니다. 원본을 텍스트로 바꾼 원문은 설정이 허락하면 레포 밖 원문 폴더(`origins.dir`)에 모아 두고, 사진, 엑셀, 녹음, 영상, PDF 같은 원래 파일은 외부에 두어 링크로 가리킵니다.

## 1. 채널과 등급 확인

자료가 어느 채널에서 왔는지 정하고 `lore.config.yaml`의 `channels`에서 등급을 찾습니다.

- `excluded`: 읽지 않습니다. 이 자료는 쓸 수 없다고 사람에게 알리고 멈춥니다.
- `sensitive` 또는 설정에 없는 채널: 내용을 읽지 않습니다. 제목과 원본 링크만으로 입력을 만들고 `body`는 뺍니다. 파일이면 추출기도 부르지 않고, 원본 링크와 `origin_version`은 2절의 "원본 링크"대로 정합니다. 제목과 날짜는 파일 이름과 사람의 답으로 채웁니다.
- `normal`: 파일이면 2절, 대화나 문서면 3절로 갑니다.

원문을 원문 폴더에 둘 수 있는지도 여기서 봅니다. `lore init` 출력에 `origins.dir`이 있고 그 채널의 `originals`가 `local`일 때만 둡니다(설정의 `origins.dir`과 채널의 `originals: local`). 둘 중 하나라도 없거나 등급이 `normal`이 아니면 두지 않고, `lore add source --attach`도 거부됩니다. 원문은 어떤 경우에도 레포에 두지 않습니다.

## 2. 파일을 받았을 때

사람이 내보낸 파일(사진, 엑셀, 메모)을 받으면 추출기로 원문을 얻습니다.

- **이미 등록했는지**: 파일의 sha256으로 소스 노트를 찾습니다. `origin_version`이나 `origin_file_version`에 같은 값이 있으면 이미 등록한 파일입니다. 그 노트를 쓰고, 외부에 다시 올리지 않습니다.

  ```sh
  h=$(shasum -a 256 < board.jpg | cut -c1-64)
  grep -rlF "$h" docs/sources/
  ```

- **원래 파일을 둘 곳**: 사진, 엑셀, 녹음, 영상, PDF는 레포에 넣지 않습니다. 원래 있던 곳의 링크가 있으면 그 링크를 쓰고, 없으면 설정의 `origins.fallback`(외부 폴더)에 Google 문서로 변환하지 않고 올린 뒤 그 링크를 씁니다. `origins.fallback`이 없으면 어디에 둘지 사람에게 묻습니다. 마크다운과 텍스트 파일은 원문을 원문 폴더에 둘 때 따로 올리지 않아도 됩니다.
- **원문을 두지 않을 때**: 위 링크가 소스 노트의 `origin`이고, 파일의 sha256이 `origin_version`입니다.
- **원문을 원문 폴더에 둘 때**: 5절의 `--attach`로 텍스트 파일을 넘깁니다. `origin`과 `origin_version`은 lore가 정하므로 입력에 넣지 않습니다. 원래 파일을 외부에 두었으면 그 링크를 `origin_file`, 원래 파일의 sha256을 `origin_file_version`에 넣습니다.
  - 마크다운, 텍스트 파일(`.md`, `.txt`): 그 파일을 그대로 붙입니다. `origin_file`은 뺍니다.
  - 사진, 엑셀: 추출기가 낸 `text`를 고치지 않고 `.md` 파일로 저장해 붙입니다.
  - 녹음, 영상, PDF: 추출기가 없습니다. 사람이 전사문이나 글로 옮긴 텍스트 파일을 주면 그것을 붙이고, 없으면 원문을 두지 않는 방식으로 등록합니다.
  - 원문에는 정제하기 전 내용이 모두 들어갑니다. 원문 폴더는 레포 밖이라 커밋되지 않지만, 개인정보나 기기에 남기면 안 되는 기밀이 보이면 붙이지 않고 사람에게 알립니다.

- **추출기 찾기**: 파일 확장자를 소문자로 바꿔 `lore.config.yaml`의 `extractors`에서 `extensions`에 든 추출기를 찾습니다. 실행 파일이 있는지는 `command -v lore-extractor-image`처럼 봅니다.
- **추출기 실행**: 입력 JSON을 표준 입력으로 넘깁니다. `file`, `channel`은 꼭 넣고, `origin`은 원래 파일의 링크가 있을 때 넣습니다(원문 폴더에 둘 마크다운이나 텍스트처럼 링크가 없으면 뺍니다). `kind`, `title`, `occurred_at`은 알면 넣습니다. 이미지는 `lang`(기본 `kor+eng`), 엑셀은 `max_rows`(기본 500)를 더 받고, 그 밖의 항목은 `invalid_input`입니다. 아래는 `meeting` 채널이 `normal`로 등록된 레포의 예입니다.

  ```sh
  echo '{"file": "board.jpg", "channel": "meeting", "origin": "https://drive.google.com/file/d/board", "kind": "discussion"}' | lore-extractor-image
  ```

- **결과 읽기**: 출력의 `candidates[0]`이 후보이고, `text`가 정제하기 전 원문입니다. 실패해도 오류는 표준 출력의 `{"ok": false, "error": {"code": ..., "message": ...}}`로 나오므로, 종료 코드가 0이 아니어도 `error.code`를 봅니다.
  - `occurred_at_missing`: 파일에서 날짜를 찾지 못했습니다. 사람에게 회의나 문서의 날짜를 묻고 `occurred_at`을 넣어 다시 부릅니다.
  - `invalid_input`: 입력 JSON을 고쳐 다시 부릅니다.
  - `io`, `unreadable_file`: 파일을 읽지 못했거나 형식이 맞지 않습니다(확장자만 `.jpg`인 HEIC 사진 등). 파일을 직접 읽습니다.
  - `tool_missing`, `tool_failed`(이미지): 메시지의 설치 방법을 사람에게 알리고, 그림을 직접 볼 수 있으면 직접 읽습니다.
  - 엑셀의 날짜는 마지막으로 저장한 날입니다. 회의한 날과 같은지 사람에게 확인합니다.
  - 이미지의 `text`는 글자 인식 결과라 틀린 글자가 있을 수 있습니다. 그림을 직접 볼 수 있으면 인식한 글과 함께 보고 정제합니다. 도표와 화살표의 뜻도 그림에서 읽습니다.
- **추출기가 없을 때**: 설정에 `extractors`가 없거나(이전 판으로 설치한 레포), 등록된 추출기가 없는 형식(HEIC 사진 등)이거나, 실행 파일이 없으면 지금처럼 파일을 직접 읽습니다. 실행 파일은 lore 릴리스의 `lore-extractor-<이름>-<타깃>.tar.gz`에 있다고 알립니다.

입력 JSON을 만들 때는 후보에서 `text`를 빼고, 3절대로 정제한 `body`와 `slug`를 더합니다. 원문을 원문 폴더에 둘 때는 후보의 `origin`을 `origin_file`로, `origin_version`을 `origin_file_version`으로 이름을 바꿉니다. 후보에 `origin`이 없으면 둘 다 뺍니다.

## 3. 정제

전체를 요약하지 않고 결정에 영향을 준 내용을 뽑습니다.

- **담는 것**: 무엇을 요구했는지, 무엇에 합의했는지, 언제였는지, 누구의 역할에서 나온 말인지
- **빼는 것**: 결정과 무관한 내용, 개인정보, 레포에 두면 안 되는 기밀. 사람 이름 대신 역할을 씁니다.
- **독립성**: 원본 링크가 끊기거나 권한이 없어도 결정의 근거를 이해할 수 있을 만큼 적습니다. 원문 폴더는 그 기기에만 있으므로, 원문을 두어도 소스 노트 본문은 정제해서 적습니다.

## 4. 입력 JSON

```json
{
  "title": "재시도 횟수 상향 요청",
  "slug": "retry-count",
  "kind": "discussion",
  "channel": "kakaotalk",
  "origin": "https://drive.google.com/file/d/retry-count",
  "origin_version": "2026-11-10T14:02:00+09:00",
  "occurred_at": "2026-11-10",
  "body": "- 운영 담당이 야간 정산 시간대에 3회 재시도로는 실패가 남는다고 알림\n- 5회까지 늘려 달라고 요청\n"
}
```

- `kind`: `discussion`(대화, 회의), `client-doc`(고객 문서), `evidence`(작업 착수 증거), `reference`(참고자료)
- `origin`: 원본의 링크입니다. 링크가 없는 파일은 `origins.fallback` 폴더에 올린 뒤 그 링크를 씁니다.
- `origin_version`: 원본의 해시나 수정 시각입니다. 원본이 바뀌었는지 판단할 때 씁니다.
- `occurred_at`: 논의나 문서가 만들어진 날입니다.

원문을 원문 폴더에 둘 때(`--attach`)는 `origin`과 `origin_version`을 빼고, 외부에 둔 원래 파일이 있으면 `origin_file`과 `origin_file_version`을 넣습니다. 아래는 `meeting` 채널이 `normal`이고 `originals: local`인 레포의 예입니다.

```json
{
  "title": "재시도 방식 화이트보드",
  "slug": "retry-board",
  "kind": "discussion",
  "channel": "meeting",
  "origin_file": "https://drive.google.com/file/d/board",
  "origin_file_version": "6b1f0c0e4b5d7a3c9e2f8a1d0b4c6e7f9a2b3c4d5e6f708192a3b4c5d6e7f809",
  "occurred_at": "2026-11-10",
  "body": "- 재시도는 3회에서 5회로 늘리기로 함\n- 간격은 그대로 둠\n"
}
```

- `origin_file`: 외부에 둔 원래 파일(사진, 엑셀 등)의 링크입니다. 원래 파일이 따로 없으면 뺍니다.
- `origin_file_version`: 원래 파일의 sha256입니다. 같은 파일을 두 번 등록하지 않게 2절에서 찾아보는 값입니다.

## 5. 등록

입력을 파일로 저장하고 넘깁니다.

```sh
lore add source --from source.json
```

출력의 `change`가 `unchanged`면 같은 판의 원본이 이미 등록되어 있다는 뜻입니다. `sensitivity`가 `sensitive`면 본문은 저장되지 않았습니다.

원문을 원문 폴더에 둘 때는 텍스트 파일을 `--attach`로 함께 넘깁니다.

```sh
lore add source --from source.json --attach board.md
```

lore가 파일을 레포 밖 `<origins.dir>/<소스 노트 ID>.<확장자>`로 복사하고, 소스 노트의 `origin`에 기기마다 다른 경로 대신 `local:<소스 노트 ID>.<확장자>`를, `origin_version`에 그 텍스트의 sha256을 적습니다. 출력의 `attached`가 이 기기에 복사한 경로입니다. 거부되면 `error.problems[0].code`를 봅니다.

- `origins_dir_missing`, `attach_not_allowed`: 설정이 원문 보관을 허락하지 않습니다. `--attach` 없이 원본 링크를 `origin`으로 넘깁니다. 설정을 바꿀지는 사람이 정합니다.
- `attach_unsupported`: `.md`, `.txt`만 받습니다. 다른 형식은 추출기로 텍스트를 만들어 붙입니다.
- `attach_not_text`: UTF-8 텍스트가 아닙니다. 다른 인코딩이면 UTF-8로 바꾼 파일을 붙입니다. 예를 들어 CP949(EUC-KR)면 `iconv -f cp949 -t utf-8 board.txt > board.utf8.txt`입니다.
- `attach_too_large`: 설정의 `origins.max_bytes`(기본 1MB)를 넘었습니다. 사람에게 알리고 어떻게 할지 묻습니다.
- `unexpected_field`: `--attach`와 함께 `origin`, `origin_version`을 넣었거나, `--attach` 없이 `origin_file`, `origin_file_version`을 넣었습니다.

원문 폴더의 원문을 고치면 그 기기의 `lore check`에서 소스 노트 신선도가 실패합니다. 고친 파일을 `--attach`로 다시 넘겨 소스 노트를 갱신합니다. 원문이 없는 기기와 CI에서는 실패하지 않고 확인하지 못한 건수(`unchecked`)로 셉니다.

예전 버전(0.8.0, 0.9.0)에서 레포에 둔 원문은 `lore check`가 `origin_in_repo`나 `original_in_repo`로 알립니다. 그 원문 파일을 그대로 `--attach`로 다시 넘기면(입력은 처음 등록할 때와 같게, `origin_file`이 있던 노트면 그 링크도 함께) lore가 원문 폴더로 옮기고 레포의 파일을 지웁니다. 출력의 `removed`가 지운 레포 경로입니다. 바뀐 소스 노트와 지워진 파일을 함께 커밋합니다. 노트가 가리키지 않는 원문 파일(`original_in_repo`)은 사람에게 확인한 뒤 `git rm`으로 지웁니다.

링크를 `origin`으로 등록해 둔 소스 노트에 원문을 붙일 때는, 입력의 `origin_file`에 그 노트의 `origin`(옛 링크)을 넣고 `--attach`로 넘깁니다. 새 노트를 만들지 않고 그 노트를 갱신하며, ID는 그대로이고 `origin`은 `local:<그 노트의 ID>.<확장자>`가, 옛 링크는 `origin_file`이 됩니다. `origin_file` 없이 넘겨 `id_exists`가 나오면 오류의 `hint`가 넣을 링크를 알려 줍니다.

## 6. 등급이 바뀌었을 때

채널의 등급이나 `originals` 설정을 바꿔도 이미 만든 소스 노트의 본문과 원문 폴더의 원문은 그대로 남습니다. `lore check`의 소스 노트 등급 검사가 그런 노트를 실패로 알립니다.

- `sensitivity_changed`: 채널이 `normal`이 아니게 됐는데 노트에 본문이 남아 있습니다.
- `original_not_allowed`: 채널이 원문을 두지 않게 됐는데 노트가 원문 폴더의 원문(`local:`)을 가리킵니다.

정리는 `lore add source`로 합니다. 소스 노트와 원문 파일을 손으로 고치거나 지우지 않습니다.

1. 채널이 `sensitive`가 됐으면 소스 노트의 본문과 원문 폴더의 원문을 읽지 않습니다. 머리말만 봅니다.
2. 넘길 링크를 정합니다. 노트에 `origin_file`이 있으면 그 링크입니다. 없으면 원문 폴더의 원문 파일(`lore why <노트 ID>`의 `origin_path`)을 내용을 읽지 않고 설정의 `origins.fallback` 폴더에 올린 뒤 그 링크를 씁니다. `origins.fallback`이 없거나 올릴 도구가 없으면 사람에게 원본을 둘 곳의 링크를 묻습니다.
3. 그 링크를 `origin`으로, 노트의 `title`, `kind`, `channel`을 그대로 넣어 `--attach` 없이 `lore add source`를 실행합니다. `slug`와 `occurred_at`도 노트의 원래 값을 그대로 넣습니다. 노트 ID가 `SRC-20261110-retry-board`면 `occurred_at`은 `2026-11-10`, `slug`는 `retry-board`입니다. `origin_file`이 없는 노트는 lore가 이 ID로 찾으므로, 하나라도 다르면 `id_exists`로 막히거나 다른 노트가 새로 생깁니다. `sensitive` 채널이면 `body`는 넣지 않습니다. `origin_version`은 `origin_file_version`이 있으면 그 값을, 없으면 올린 파일의 sha256이나 수정 시각을 넣습니다.
4. 출력의 `removed`가 lore가 이 기기에서 지운 원문의 경로입니다. 다른 기기에 같은 원문이 있으면 그 기기에서 지우라고 사람에게 알립니다. `sensitivity`가 `sensitive`면 본문도 지워졌습니다. `lore build`를 다시 실행하고, 바뀐 소스 노트를 커밋합니다.

- 채널이 `excluded`가 됐으면 `lore add source`가 받지 않습니다. 소스 노트와 원문을 지울지는 사람이 정합니다.
- 이미 푸시한 본문과, 예전 버전에서 레포에 둔 원문은 git 이력에 남습니다. 이력까지 지울지는 사람이 정합니다. 스킬은 이력을 고치지 않고, 남는다는 것만 알립니다.
- `channel`이 없는 예전 노트는 이 검사가 확인하지 못합니다. 같은 `origin`으로 `lore add source`를 다시 실행하면 `channel`이 채워집니다.

## 7. 연결

- 이 자료를 근거로 내린 결정의 `--sources`에 출력의 `id`를 넣습니다.
- 입력 JSON 파일과 `--attach`로 넘긴 파일은 레포에 커밋하지 않습니다. 원문은 lore가 레포 밖 원문 폴더에 복사해 두었습니다.
- `lore build`로 `docs/INDEX.md`를 다시 만듭니다.
