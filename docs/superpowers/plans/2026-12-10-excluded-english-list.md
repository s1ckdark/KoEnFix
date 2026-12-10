# 제외할 영문 목록 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 사용자가 메뉴에서 관리하는 "제외할 영문" 목록을 추가해, 목록의 영문은 `Space`·따옴표·`Shift + Space` 어느 키로도 한글로 바뀌지 않게 한다.

**Architecture:** 학습 목록(`LearnedEnToKoList`)과 별도인 `ExcludedEnglishList` 값 타입을 두고 `UserDefaults`에 따로 저장한다. 판정은 `TypoDetector.shouldAutoConvertEnToKo`의 새 매개변수와 엔진의 `Shift + Space` 분기에서 학습 목록보다 먼저 본다. 메뉴에 하위 메뉴와 `NSAlert` 입력창을 둔다.

**Tech Stack:** Swift 단일 파일(`Sources/KoEnFix.swift`), Cocoa, Carbon. 테스트는 앱 내장 `--self-test`.

**Spec:** `docs/superpowers/specs/2026-12-10-excluded-english-list-design.md`

## 코드 리뷰 이후 바뀐 것

아래 태스크는 실행한 그대로의 계획이다. 최종 리뷰에서 반영한 수정 세 가지는 여기에 없고, 최종 상태는 spec이 기준이다.

- 입력창의 `취소` 버튼에 `Esc`를 붙였다.
- `ExcludedEnglishList.loadFromDefaults()`가 `normalized(_:)`를 거쳐 소문자, 빈 값, 중복을 정리한다. 그래서 Task 1의 "`LearnedEnToKoList`와 같은 방식"은 맞지 않고, 섹션 11에는 `normalized` 검증 3줄이 더 있다.
- README 문안은 Task 3의 "열려 있는 동안 자동 변환은 멈춥니다" 대신 키 처리 전부(`Shift + Space`, Ctrl 조합키 전환, 터미널 Enter 교정 포함)가 멈춘다고 적는다.

## Global Constraints

- 코드는 `Sources/KoEnFix.swift` 한 파일에만 둔다. 설치 스크립트가 이 파일 하나를 `swiftc`로 컴파일한다. 새 의존성 없음.
- `UserDefaults` 키: `excludedEnglish` (`[String]`, 소문자, 최근 추가가 앞).
- 제외 목록은 "학습 목록 비우기"로 지워지지 않고 개수 상한이 없다.
- 한글 모드의 한글 → 영문 변환(Space, Enter 교정, Ctrl 조합)은 바꾸지 않는다.
- 메뉴·입력창 문구(그대로 사용): 하위 메뉴 제목 `제외할 영문`, 항목 `단어 추가…`, 빈 목록 `(없음)`, 단어 항목 툴팁 `누르면 제외 목록에서 뺍니다`. 입력창 제목 `제외할 영문 추가`, 안내 `공백이나 쉼표로 여러 단어를 넣을 수 있습니다. 영문자만 받습니다.`, 오류 `영문자만 넣을 수 있습니다: ` + 잘못된 토큰을 `, `로 이은 것, 버튼 `추가`, `취소`.
- 테스트 명령: `./scripts/setup-koen-fix.sh --test` → 마지막 줄 `🎉 All KoEnFix self-tests passed!`, 종료 코드 0. 변경 전 기준 PASS 201개.
- **커밋하지 않는다.** 이 저장소 소유자의 규칙상 커밋·푸시는 별도 작업자가 한다. 각 태스크는 변경을 작업 트리에 남기고 끝난다.

## Review Focus

1. 대문자로 친 제외 단어(`DB` + Space, `Db` + Shift+Space)도 바뀌지 않아야 한다 → Task 1 `contains` 대소문자 테스트, `isExcluded` 판정 테스트.
2. 입력창에 한글(`유`)이나 숫자 섞인 토큰(`db2`)을 넣으면 아무것도 추가되지 않고 오류가 보여야 한다 → Task 1 `parseInput` 테스트, Task 3 입력창 루프.
3. 같은 단어를 두 번, 또는 대소문자만 다르게 넣어도 항목은 하나여야 한다 → Task 1 `add` 중복 테스트, `parseInput` 중복 테스트.
4. 이미 "Space로 바꿀 영문"에 있던 단어를 제외하면 학습 목록에서 지워지고, 남아 있더라도 제외가 이긴다 → Task 1 `forget` 테스트와 `.accept` + `isExcluded` 테스트.
5. 입력창에 적극 모드로 `dkssud` + Space처럼 치는 동안 앱이 그 글자를 바꾸면 안 된다 → Task 2 일시 정지 플래그, Task 3 수동 확인.

---

### Task 1: 제외 목록 값 타입과 판정

**Files:**
- Modify: `Sources/KoEnFix.swift` — `LearnedEnToKoList`(1183–1229) 바로 뒤에 새 타입, `LearnedEnToKoList`에 메서드 추가, `TypoDetector.shouldAutoConvertEnToKo`(662–) 시그니처
- Test: `Sources/KoEnFix.swift` — `runSelfTests()`의 섹션 10 뒤, 결과 요약(`if failures == 0`) 앞에 섹션 11

**Interfaces:**
- Produces:
  - `struct ExcludedEnglishList` (`LearnedEnToKoList` 바로 뒤)
    - `static let defaultsKey = "excludedEnglish"`
    - `private(set) var words: [String]` — 소문자, 최근 추가가 앞
    - `func contains(_ english: String) -> Bool` — 대소문자 무시
    - `mutating func add(_ english: String)` — 소문자로 바꿔 맨 앞에 넣는다. 이미 있으면 기존 항목을 빼고 맨 앞으로. 빈 문자열은 무시
    - `mutating func remove(_ english: String)` — 대소문자 무시
    - `static func parseInput(_ text: String) -> (valid: [String], invalid: [String])`
    - `static func loadFromDefaults() -> ExcludedEnglishList`, `func saveToDefaults()` — `LearnedEnToKoList`와 같은 방식
  - `LearnedEnToKoList.forget(_ english: String)` (mutating) — 두 목록에서 대소문자 무시로 같은 항목을 모두 지운다
  - `TypoDetector.shouldAutoConvertEnToKo(sim:mode:learned:isExcluded: Bool = false) -> Bool` — `isExcluded`가 참이면 다른 어떤 검사보다 먼저 `false`

`parseInput` 규칙: 공백·줄바꿈·`,`로 나누고 빈 토큰은 버린다. 모든 글자가 ASCII 영문자(a–z, A–Z)인 토큰만 유효하다. 유효 토큰은 소문자로 바꾸고 처음 나온 순서대로 중복을 없앤다. 무효 토큰은 친 그대로 순서대로 모은다.

- [ ] **Step 1: 섹션 11 테스트 작성**

```swift
    // 11. Excluded English words never become Korean, whatever the learned lists say.
    do {
        let parsed = ExcludedEnglishList.parseInput("db, PR  ssh\nDB")
        expect(parsed.valid == ["db", "pr", "ssh"], "Input splits on spaces, commas and newlines, lowercases, dedups")
        expect(parsed.invalid.isEmpty, "Letter-only input has no invalid tokens")
        let mixed = ExcludedEnglishList.parseInput("유 db2 db")
        expect(mixed.valid == ["db"] && mixed.invalid == ["유", "db2"], "Hangul and digits are reported, not added")
        let blank = ExcludedEnglishList.parseInput("  ,  ")
        expect(blank.valid.isEmpty && blank.invalid.isEmpty, "Blank input adds nothing and reports nothing")

        var excluded = ExcludedEnglishList()
        excluded.add("DB")
        expect(excluded.words == ["db"], "Excluded words are stored lowercased")
        expect(excluded.contains("db") && excluded.contains("Db") && excluded.contains("DB"), "Exclusion ignores case")
        expect(!excluded.contains("dbx"), "Only the whole word is excluded")
        excluded.add("pr")
        excluded.add("db")
        expect(excluded.words == ["db", "pr"], "Adding again moves the word to the top without a duplicate")
        excluded.add("")
        expect(excluded.words == ["db", "pr"], "An empty word is ignored")
        excluded.remove("DB")
        expect(excluded.words == ["pr"], "Removal ignores case")

        var list = LearnedEnToKoList()
        list.rememberAccept("work")
        list.rememberAccept("db")
        list.rememberReject("DB")
        list.forget("db")
        expect(list.accept == ["work"] && list.reject.isEmpty, "Excluding a word forgets it in both learned lists, any case")

        let db = HangulAutomata.simulate(HangulAutomata.strokes(fromEnglish: "db")!)
        expect(
            TypoDetector.shouldAutoConvertEnToKo(sim: db, mode: .aggressive, learned: .accept),
            "A learned 'db' converts on Space (the reported bug)"
        )
        expect(
            !TypoDetector.shouldAutoConvertEnToKo(sim: db, mode: .aggressive, learned: .accept, isExcluded: true),
            "Exclusion outranks a learned accept"
        )
        let hello = HangulAutomata.simulate(HangulAutomata.strokes(fromEnglish: "dkssud")!)
        expect(
            !TypoDetector.shouldAutoConvertEnToKo(sim: hello, mode: .aggressive, isExcluded: true),
            "Exclusion outranks the heuristic"
        )
        expect(
            TypoDetector.shouldAutoConvertEnToKo(sim: hello, mode: .aggressive),
            "Words not excluded still convert"
        )
    }
```

- [ ] **Step 2: 실패 확인**

Run: `./scripts/setup-koen-fix.sh --test`
Expected: 컴파일 오류 — `cannot find 'ExcludedEnglishList' in scope` 등.

- [ ] **Step 3: Interfaces의 타입·메서드 구현**

- [ ] **Step 4: 통과 확인**

Run: `./scripts/setup-koen-fix.sh --test`
Expected: `🎉 All KoEnFix self-tests passed!`, 종료 코드 0, 섹션 11의 PASS 포함 기존 201개보다 많음.

- [ ] **Step 5: 작업 트리에 남긴다 (커밋하지 않음)**

---

### Task 2: 엔진 연결

**Files:**
- Modify: `Sources/KoEnFix.swift` — `KoEnFixEngine` 속성(1339 부근), `init`(1384), 학습 함수들(1426–1442) 옆, `handleEvent`(1539 `guard isEnabled` 앞), `handleManualTrigger`(1652–1726), `autoConvertWord`(1781)

**Interfaces:**
- Consumes: Task 1의 `ExcludedEnglishList`, `LearnedEnToKoList.forget`, `shouldAutoConvertEnToKo(..., isExcluded:)`
- Produces (Task 3이 사용):
  - `private(set) var excludedList: ExcludedEnglishList` — `init`에서 `loadFromDefaults()`
  - `func addExcludedWords(_ words: [String])` — 각 단어를 `excludedList.add`, `learnedList.forget`; 두 목록 저장; `onStateChange?()` 한 번
  - `func removeExcludedWord(_ word: String)` — 제거, 저장, `onStateChange?()`
  - `var isSuspendedForTextEntry: Bool` — 저장하지 않는다. 참이면 `handleEvent`는 자체 이벤트 검사 직후 `resetTracking()`하고 이벤트를 그대로 통과시킨다

- [ ] **Step 1: 속성·메서드 추가와 로드**

- [ ] **Step 2: `autoConvertWord`의 영문 → 한글 판정에 `isExcluded: excludedList.contains(sim.englishText)` 전달**

- [ ] **Step 3: `handleManualTrigger`에서 제외 단어는 입력기만 전환**

- Case 1(버퍼에 단어, 영문 모드): `excludedList.contains(sim.englishText)`면 `resetTracking()`, `performInputSourceToggle(currentlyKorean: false)`, `return nil`. `learnAccept`를 부르지 않는다.
- Case 2(`lastWordBeforeSpace`, `wasKorean == false`): 제외 단어면 `finishedKorean`과 같이 변환을 건너뛰고 아래 Case 3의 입력기 전환으로 떨어진다.
- 한글 모드 분기는 그대로 둔다.

- [ ] **Step 4: `handleEvent`에 일시 정지 분기 추가** (`userData` 검사 두 개 뒤, `guard isEnabled` 앞)

- [ ] **Step 5: 전체 테스트 통과 확인**

Run: `./scripts/setup-koen-fix.sh --test`
Expected: `🎉 All KoEnFix self-tests passed!`, 종료 코드 0.

- [ ] **Step 6: 작업 트리에 남긴다 (커밋하지 않음)**

---

### Task 3: 메뉴, 입력창, README

**Files:**
- Modify: `Sources/KoEnFix.swift` — `AppDelegate.rebuildMenu`(2296–2304), 액션 메서드들(2355 부근)
- Modify: `README.md` — "메뉴", "Shift + Space", "목록" 절

**Interfaces:**
- Consumes: Task 2의 `excludedList`, `addExcludedWords`, `removeExcludedWord`, `isSuspendedForTextEntry`; Task 1의 `ExcludedEnglishList.parseInput`; 기존 `InputSourceManager.switchToEnglish()`

- [ ] **Step 1: 하위 메뉴**

`ctrlComboItem` 뒤 구분선 다음, `appendLearnedMenu` 두 줄 앞에 `제외할 영문` 하위 메뉴를 넣는다. 첫 항목 `단어 추가…`(→ `promptExcludedWords`), 구분선, 그다음 `excludedList.words` 전부를 항목으로(제목은 단어, `representedObject`는 단어, 툴팁 고정 문구, → `removeExcludedWord(_:)`). 비어 있으면 비활성 `(없음)`. 그 뒤에 구분선을 둬 학습 목록과 나눈다.

- [ ] **Step 2: `@objc private func promptExcludedWords()`**

순서: `NSApp.activate(ignoringOtherApps: true)` → `InputSourceManager.switchToEnglish()` → `isSuspendedForTextEntry = true`(함수를 나갈 때 `defer`로 `false`) → 240×24 `NSTextField` 액세서리를 단 `NSAlert`(문구는 Global Constraints). 루프: `runModal()`이 `추가`가 아니면 끝. `parseInput` 결과에 무효 토큰이 있으면 아무것도 넣지 않고 `informativeText`를 오류 문구로 바꾸고 입력값을 둔 채 다시 띄운다. 무효가 없고 유효가 있으면 `addExcludedWords(valid)` 후 끝. 둘 다 비면 그냥 끝. 입력창이 처음 키 포커스를 갖도록 `alert.window.initialFirstResponder`를 텍스트 필드로.

- [ ] **Step 3: `@objc private func removeExcludedWord(_ sender: NSMenuItem)`** — `representedObject as? String`을 엔진에 넘긴다

- [ ] **Step 4: README 수정**

- "메뉴" 절 적극 모드 항목: `아래 목록도 이 모드에서만 적용됩니다.` → `아래 학습 목록도 이 모드에서만 적용됩니다.`
- "Shift + Space" 절 영문 항목 끝에 추가: `제외할 영문에 넣은 단어는 바꾸지 않고 입력기만 바꿉니다.`
- "목록" 절 맨 앞에 아래 문단을 넣고, 기존 첫 문장 `적극 모드의 영문 → 한글 변환만 목록을 봅니다.`를 `아래 두 학습 목록은 적극 모드의 영문 → 한글 변환만 봅니다.`로, `학습 목록 비우기`의 설명을 `두 학습 목록을 모두 지웁니다. 제외할 영문은 남습니다.`로 바꾼다.

```markdown
**제외할 영문**은 직접 관리하는 목록입니다. 여기 넣은 영문은 `Space`, 따옴표, `Shift + Space` 어느 키로도 한글로 바뀌지 않고, 모든 모드에 적용됩니다. 그 단어 바로 뒤에서 `Shift + Space`를 누르면 단어는 그대로 두고 입력기만 바꿉니다. `db`처럼 짧은 약어를 넣어 두면 좋습니다.

- 메뉴의 **제외할 영문 → 단어 추가…**에서 넣습니다. 공백이나 쉼표로 여러 단어를 한 번에 넣을 수 있고, 영문자만 받습니다. 입력창이 열리면 입력기가 ABC로 바뀌고, 열려 있는 동안 자동 변환은 멈춥니다.
- 대소문자를 구분하지 않습니다. `db`를 넣으면 `DB`, `Db`도 그대로 둡니다.
- 목록의 단어를 누르면 뺍니다.
- 넣은 단어는 아래 학습 목록에서 지워집니다. 이 목록은 **학습 목록 비우기**로 지워지지 않고, 개수 제한도 없습니다.
```

- [ ] **Step 5: 전체 테스트 통과 확인**

Run: `./scripts/setup-koen-fix.sh --test`
Expected: `🎉 All KoEnFix self-tests passed!`, 종료 코드 0.

- [ ] **Step 6: 작업 트리에 남긴다 (커밋하지 않음)**

---

## 설치 후 수동 확인 (사용자 확인 필요)

`--install`은 앱을 다시 서명해 손쉬운 사용 허용이 풀릴 수 있으므로, 설치는 사용자 확인 후 한다. 적극 모드, 영문 입력기에서:

1. 메뉴 `제외할 영문 → 단어 추가…`로 `db` 추가 → 하위 메뉴에 `db`. 학습 목록에 `db`가 있었다면 거기서 사라짐
2. `db` + `Space` → `db ` 그대로
3. `db ` 직후 `Shift + Space` → `db ` 그대로, 입력기 두벌식
4. `db` 치는 중 `Shift + Space` → `db` 그대로, 입력기 두벌식
5. `dkssud` + `Space` → `안녕 ` (다른 단어는 그대로 동작)
6. 입력창에서 `dkssud` + `Space`를 쳐도 바뀌지 않음, `유` 입력 시 오류 문구
7. 하위 메뉴의 `db` 클릭 → 목록에서 빠짐. `학습 목록 비우기` 후에도 다른 제외 단어는 남음
