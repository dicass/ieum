# Cockpit에서 이음 OCR과 번역 사용하기

이음 0.11.48 (122)부터 지원한다. 화면 OCR은 macOS 14 이상, Apple 번역은 macOS 15 이상에서 사용할 수 있다. 이음 설정에서 Stream Deck 연동을 켜고 Cockpit 연결에 **글자 추출** 권한을 허용한다. 화면 영역을 읽을 때는 macOS 화면 기록 권한도 필요하다. [연결과 권한](SECURITY.md)

## 버튼 매핑

아래 JSON은 공통 헤더를 제외한 요청 본문이다. 짧게 누르기와 길게 누르기는 Cockpit이 판별해 한 번의 누름에 한 명령만 전송한다.

| 버튼 | 요청 본문 | 성공 시 동작 |
| --- | --- | --- |
| 1-3 OCR 짧게 | `{"command":"ocr.region","copyOriginal":true}` | 화면에서 글자를 읽고 원문을 현재 Mac에 복사한다. |
| 1-3 OCR 길게 | `{"command":"ocr.translate","source":"region","copyOriginal":true}` | 같은 작업에서 인식한 원문을 보관·복사하고 같은 문자열을 번역한다. |
| 2-3 번역 짧게 | `{"command":"ocr.translate","source":"clipboard"}` | 지원 여부를 확인하고 호출한다. 복사한 로컬 파일, 텍스트, PDF 또는 이미지의 내용을 번역한다. 비어 있으면 입력을 기다린다. |
| 기존 2-3 번역 짧게 | `{"command":"ocr.translate","source":"clipboardText"}` | 기존 버튼을 그대로 사용할 수 있다. `clipboard`가 지원되는 빌드에서는 이 명령도 텍스트·이미지·파일을 자동으로 읽는다. |
| 2-3 번역 길게 | `{"command":"ocr.translate","source":"manual"}` | 빈 입력창을 열고 입력란에 포커스를 둔다. 입력·붙여넣기·수정 후 번역을 누른다. |
| 이전 OCR 결과 번역 | `{"command":"ocr.translate","source":"ocrResult","sourceResultId":"<resultId>","target":"ja"}` | 현재 세션의 마지막 OCR 원문을 일본어로 번역한다. 편집칸의 수정이나 클립보드 변경은 원문에 영향을 주지 않는다. |
| 표시된 번역문 복사 | `{"command":"ocr.copyTranslation","target":"<translationResultId>"}` | 표시된 결과 ID가 일치하면 번역문을 현재 Mac에 복사한다. |

## 소켓과 요청

로그인 사용자 전용 Unix 소켓 `~/Library/Application Support/Ieum/StreamDeck/control.sock`에 연결한다. 한 연결에 UTF-8 JSON 한 줄과 LF를 보내고 응답 한 줄을 읽는다. 요청은 LF 포함 4,096바이트 이내다. 호출마다 새 UUID를 만들고 만료 시각을 Unix 밀리초로 지정한다. 서버는 수신 시점에서 최대 3초 뒤까지 허용한다. 예를 들어 다음은 완전한 요청 한 줄을 만든다.

```js
const id = crypto.randomUUID();
const line = JSON.stringify({
  version: 1, id, expires: Date.now() + 1400, sessionId,
  command: "ocr.translate", source: "region", copyOriginal: true, target: "ko"
}) + "\n";
```

1. 먼저 `ocr.status`로 최상위 `sessionId`와 `states.ocr`를 읽는다. 이후 요청에는 받은 세션 ID를 보낸다. `source:"ocrResult"`에는 필수다.
2. `actions`는 지금 호출할 수 있는 동작 이름이다. `translate`가 있고 `translationSources`에 원하는 입력이 있는지 확인한다. `ocrResult`는 보관한 원문이 있을 때만 나타난다. `supportsCopyOriginal:true`를 확인한 뒤 명시적 복사를 요청한다. 이 필드들이 없는 구버전에서는 새 버튼 동작을 비활성화한다. 구버전 서버는 알 수 없는 필드를 무시하므로 클립보드·직접 입력 명령을 보내면 영역 선택이 열릴 수 있다.
3. `ocr.translate`의 `source`를 생략하면 `region`이다. `target`은 선택적 도착 언어 코드다. 생략하면 앱 기본값을 사용한다. `sourceResultId`는 `ocrResult`에서만 허용한다. `copyOriginal`은 `ocr.region`과 영역 번역에서만 허용한다. 생략한 `ocr.region`은 앱의 자동 복사 설정을 따르고, 생략한 영역 번역은 원문을 복사하지 않는다.
4. 클립보드 글은 수신 시점의 클립보드 변경 번호로 한 번만 읽는다. 읽은 뒤에는 클립보드가 바뀌어도 같은 글을 번역한다. 읽기 전에 교체된 경우에는 새 내용을 읽지 않고 입력 대기로 전환한다. 입력창의 초기화는 Mac 클립보드를 보존한다.

## 하나의 요청 추적하기

다음은 OCR 길게 누르기의 응답 예시다. 표에는 바뀌는 필드만 발췌했다. `A`는 버튼 요청 UUID, `S`는 현재 이음 세션 ID다. 실제 응답에는 UUID 문자열이 들어간다. `operation.get` 조회 자체에는 매번 새 요청 UUID를 쓰고 `target:"A"`를 보낸다. 빠른 단계는 폴링 사이에 지나갈 수 있다.

| 시점 | 응답 필드 예시 |
| --- | --- |
| 명령 접수 | `{"id":"A","ok":true,"busy":true,"sessionId":"S","operation":{"operationId":"A","command":"ocr.translate","phase":"accepted"}}` |
| 영역 선택 | `states.ocr` → `{"phase":"waitingRegion","needsInput":true,"canCancel":true,"inputKind":"region"}` |
| 인식 중 | `operation` → `{"operationId":"A","phase":"recognizing"}` |
| 원문 복사 중 | `operation` → `{"operationId":"A","phase":"copying","originalCopy":"pending","resultId":"A"}` |
| 번역 중 | `operation` → `{"operationId":"A","phase":"processing","originalCopy":"copied","resultId":"A"}` |
| 번역 완료 | `operation` → `{"operationId":"A","phase":"completed","code":"translated","originalCopy":"copied","resultId":"A","translationResultId":"A"}` |
| 번역 실패 | `operation` → `{"operationId":"A","phase":"failed","code":"translationFailed","originalCopy":"copied","resultId":"A"}` |
| 원문 복사 실패 후 번역 성공 | `operation` → `{"operationId":"A","phase":"completed","code":"translatedOriginalCopyFailed","originalCopy":"failed","resultId":"A","translationResultId":"A"}` |

`clipboard` 지원은 `translationSources`에 해당 값이 있는지 확인한다. 새 빌드는 기존 `clipboardText` 버튼에도 자동 판별을 적용한다. `clipboard`를 광고하지 않는 구버전에서는 `clipboardText`로 글만 번역할 수 있다. Finder 파일은 경로 텍스트 대신 파일 내용을 읽는다. 이미지와 스캔 PDF는 `recognizing`, 문서 읽기는 `readingInput`, 구간 번역은 `processing`으로 표시된다. 같은 작업 ID가 여러 구간을 거칠 수 있다. 파일·페이지·입력 용량에 고정 상한을 적용하지 않는다. 실패 시 `failed`와 `readFailed`, `unsupportedFile`, `protectedDocument`, `recognitionFailed`, `noText`, `translationFailed` 중 해당 코드를 반환한다. 부분 번역은 팝업에서만 볼 수 있고 성공한 최종 결과만 복사 ID를 받는다.

기존 `clipboardText` 입력은 `readingInput`에서 읽고 글이 있으면 `processing`으로 이동한다. 빈 값·공백이면 `{"phase":"waitingInput","code":"noClipboardText"}`, 읽기 전에 내용이 바뀌면 `code:"clipboardChanged"`다. 보호된 내용은 `protectedClipboard`와 함께 빈 입력창을 연다. 이 기존 호출은 클립보드 자체를 읽지 못하면 기존처럼 `waitingInput/readFailed`와 함께 직접 입력을 안내한다. 직접 입력은 `waitingInput`에서 시작한다. 이때 `states.ocr.needsInput`과 `canCancel`은 모두 참이다. 사용자가 번역을 누르면 **같은 A**가 `processing`으로 이동한다.

OCR 짧게 누르기에서 복사가 성공하면 `completed/recognizedAndCopied`, 실패하면 `failed/recognizedCopyFailed`다. 둘 다 OCR이 성공했다면 `resultId`로 원문을 다시 사용할 수 있다. `originalCopy`는 명시적으로 요청한 복사의 결과다. `copied`는 해당 시점 복사 성공을 뜻한다. 사용자가 나중에 바꾼 클립보드는 복원하지 않는다. 번역문 복사는 `states.ocr.actions`에 `copyTranslation`이 있고 `states.ocr.translationResultId`가 있을 때 해당 ID를 대상으로 호출한다. 복사 성공 응답의 코드는 `copied`다.

## 취소·실패·재연결

- 취소 버튼은 `states.ocr.canCancel`일 때만 활성화한다. `{"command":"ocr.cancel","target":"A"}`에 돌아오는 `code:"cancelRequested"`는 취소 명령의 접수다. 원래 작업 A를 다시 조회해 `phase:"cancelled"`를 확인한다. 선택 도구가 종료되는 동안 `cancelRequested`에 머무를 수 있다. 인식 중 취소하면 `originalCopy` 필드가 없다. 원문 복사 단계에서 쓰기 전에 취소하면 `originalCopy:"cancelled"`, 복사 완료 뒤 취소하면 `"copied"`가 남는다.
- 결과 ID는 원래 작업의 UUID다. 상태의 `resultId`는 현재 보관한 OCR 원문, `translationResultId`는 현재 표시된 번역문이다. 후속 OCR이나 원문 비우기, 팝업 닫기, 재번역, 앱 재시작 후에는 상태를 다시 읽는다. 지난 기록의 ID가 현재 결과를 보장하지 않는다. 원문과 번역문 본문은 OCR 응답과 작업 로그에 담지 않는다.
- 번역창에서 완료·오류 후 ‘초기화’를 누르면 새 직접 입력 작업을 시작한다. 기존 번역문 복사 ID는 만료되고 OCR 원문 ID와 클립보드는 유지된다. 이력 열람·삭제는 현재 작업과 독립적이며, 이전 번역을 열람해도 그 복사 ID가 다시 유효해지지 않는다. 번역 이력은 로컬 UI에서만 조회한다.
- `staleOperation`은 지정한 결과·작업이 현재 대상과 다르다는 뜻이다. `sessionChanged`는 앱 재시작, `sessionRequired`는 결과 재사용 요청의 세션 누락이다. 지원하지 않는 입력·필드 조합은 `invalidSource`, 잘못된 언어 형식은 `invalidTarget`, 지원하지 않는 언어는 `unsupportedLanguage`다. 연결 승인·기능 권한·앱 기능을 각각 확인할 오류는 `pairingRequired`, `scopeDenied`, `disabled`다.
- 소켓 응답을 잃으면 같은 세션의 `operation.get(target:A)`로 복구한다. 동일 UUID와 동일 인자를 재전송하면 최초 접수 응답을 돌려준다. 다른 인자로 재사용하면 `idConflict`다. `ok:true`인 조회에서도 작업 자체는 `failed`일 수 있으므로 `operation.phase/code`를 읽는다. `states.ocr.lastResult`는 최근 종료 작업이다. `unknownOperation`은 결과 미확인이므로 OCR·복사를 자동으로 다시 실행하지 않는다.
- 이음 재시작 시 작업과 결과 ID는 만료된다. 기존 페어링·재연결 키 흐름을 사용해 새 세션의 상태를 읽는다. 화면 선택 실패는 `permissionDenied` 또는 `recognitionFailed`, 읽을 글이 없으면 `noText`다. 진행 중인 작업에 대한 중복 실행은 `busy`다.
