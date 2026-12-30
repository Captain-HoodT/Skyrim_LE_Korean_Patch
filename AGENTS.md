# AGENTS.md — LE 한국어 패치 프로젝트 (SE/AE 한글패치 기반)

> 이 문서는 이 프로젝트를 이어받는 **LLM/에이전트**를 위한 안내서다.
> 목적: **SE/AE용 한글패치(Korean Skyrim Localization)를 LE(The Elder Scrolls V: Skyrim, 2011, 32비트)용 한글패치로 변환**하여 GitHub에 배포하는 것.
> 이 리포지토리는 `servaltullius/Skyrim_Translator_v6`의 **`kopatch-*` 베타 스냅샷**을 기준으로 만들어져 있다 (기준 베타는 Releases 참고). 베타는 계속 나온다. 이 문서는 새 베타가 나왔을 때 **바로 재빌드할 수 있도록** 남겨진다.

---

## 1. 작업 목표

- SE/AE 한글패치(최신 베타)의 **`interface/` + `strings/`**를 LE 원문/SE 원문 대조로 LE 형식에 맞게 호환 변환해 **LE용 한글패치**를 만든다.
- 결과물은 `dist/` 폴더에 넣는다. **이상적인 완성형: `dist/` 안에 `interface/` 와 `strings/` 폴더만 있어야 한다.**
- 그 두 폴더를 GitHub에 올리고, **그 두 폴더만 압축해 릴리즈**한다.
- 릴리즈에는 기준 베타 링크와 함께 "[Korean Skyrim Localization](https://github.com/servaltullius/Skyrim_Translator_v6)의 번역물을 활용한 LE용 번역입니다." 문구가 들어간다.

---

## 2. 입력물과 출처 (Sources)

### 2.1 SE/AE 한글패치 — 유일한 한국어 텍스트 출처
- 저장소: [Skyrim_Translator_v6](https://github.com/servaltullius/Skyrim_Translator_v6)
- 릴리즈: [Releases](https://github.com/servaltullius/Skyrim_Translator_v6/releases) — 여기서 최신 `kopatch-*` 릴리즈(zip 자산)를 받는다. (이 리포지토리의 기준 스냅샷은 Releases 참고)
- 압축 안에서 **`01-main/Interface/` 와 `01-main/strings/` 폴더만** 사용한다.
  - 압축 안 구조: `01-main/`(Interface: fontconfig.txt, fonts_en.swf, translate_english.txt / strings: 여러 파일 — Skyrim, Update, Dawnguard, HearthFires, Dragonborn, _resourcepack + cc* 다수), `03-USSEP/`, `04-USCCCP/`, `fomod/`
- **무시할 것**: FOMOD(모드매니저 설치 스크립트), USSEP/USCCCP 등 비공식 패치용 한글패치, 그 밖의 모든 부가물. 결과물에 절대 포함하지 않는다.

### 2.2 LE 원문 (영어 게임 파일)
- 원문 파일은 **원본 그대로**여야 한다 — 원본과 크기가 다른 파일(작거나 커도)은 수정본이므로 쓰지 않는다.

### 2.3 SE 원문 (영어 게임 파일)
- 원문 파일은 **원본 그대로**여야 한다 — 원본과 크기가 다른 파일(작거나 커도)은 수정본이므로 쓰지 않는다.

### 2.4 LE 기존 한글패치 (구패치)
- **구조 파악용 장치로만** 사용한다. (파일 구성, 인코딩 방식, SWF/폰트 구성, 폴더 구조 등 "어떻게 LE에서 한글이 돌아가는가"의 참고자료)
- **번역 텍스트는 단 한 단어도 사용 금지.** (오역이 많음. 구조만 얻어간다.)

---

## 3. 절대 규칙 (하드 룰 — 위반 금지)

- **R1. 텍스트 출처는 오직 둘**: LE 원문(영어) 또는 SE/AE 한글패치(기준 베타)의 번역. **창작 번역 금지.**
- **R2. LE 구 한글패치의 번역 문자열 사용 금지.** "LE에만 있으니까" 하고 가져오지도 말 것.
- **R3. 대응(매칭)이 없는 문자열은 손대지 않는다** → LE 원문(영어) 그대로 남긴다.
- **R4. 기준 베타에서 영어/원문 그대로 남아 있는 스트링은 의도된 것** → LE에서도 그대로 영어/원문 유지. 채워 넣지 말 것.
- **R5. LE의 폰트를 쓰지 않는다** — SWF로 된 폰트까지도. 기준 베타의 폰트·interface를 **LE 호환으로 변환**해 사용한다.
- **R6. 빌드용 파이썬 스크립트/도구를 리포지토리에 커밋하지 않는다.** 스크립트는 빌드 수단일 뿐이며 저장소 밖(임시 폴더)에서만 쓴다.
- **R7. 리포지토리 구성은 `interface/`, `strings/`, `README.md`, `AGENTS.md` (+ 꼭 필요한 최소 파일만, 예: LICENSE).** 그 외 금지.
- **R8. 출처 표기 필수**: README와 릴리즈 설명에 아래 문구 + 원본 프로젝트 링크:
  > "[Korean Skyrim Localization](https://github.com/servaltullius/Skyrim_Translator_v6)의 번역물을 활용한 LE용 번역입니다."
- **R9. 기준 베타는 스냅샷이다.** 완성으로 취급하지 말 것. 새 베타가 나오면 갱신 절차(§7)를 따른다.

---

## 4. 기술 메모 (반드시 실제 데이터로 검증하면서 작업)

- **스트링 파일**: `.STRINGS` / `.DLSTRINGS` / `.ILSTRINGS`
  - 레이아웃(일반적): `uint32 count` → `count × (uint32 id, uint32 offset)` → 데이터 영역.
  - `.STRINGS` = null-terminated 문자열, `.DLSTRINGS`/`.ILSTRINGS` = 길이-접두(uint32 length + bytes).
  - **id = 원문 영어 문자열의 해시(CRC32)** — 즉 id는 "원문 텍스트"가 결정한다. LE/SE 사이에 id가 달라도 원문 텍스트가 같으면 같은 문장.
- **LE 파일 세트**: `Skyrim`, `Update`, `Dawnguard`, `Hearthfire`, `Dragonborn` 계열 `*_english.STRINGS/.DLSTRINGS/.ILSTRINGS`.
- **SE 원문 파일 세트**: 위와 동일 계열 + **Creation Club(cc*) 파일 다수**. → **LE에 없는 파일/스트링은 LE 결과물에 넣을 필요 없음. 그냥 무시.**
- **인코딩**: SE/AE = **UTF-8**. LE = 1바이트 ANSI 계열 → LE에서 한글을 표시하려면 **CP949 인코딩 + 한글 폰트(SWF 포함)** 조합이 필요. (구 LE 패치의 구조를 참고해 실제 동작을 확인할 것.)
- **interface/**: `.swf`(UI), 폰트 관련 리소스(`.dds` 등), 기타 UI 리소스. 기준 베타의 interface를 LE 클라이언트(구버전 Flash/Scaleform)에서 동작하도록 변환.
- LE는 Form 43 / SE는 Form 44 — **플러그인(esp) 레코드 이식은 하지 않는다.** 작업 범위는 `interface/` + `strings/` 뿐이다.

---

## 5. 빌드 절차 (파이프라인)

> **교차검증**: 원문 2종(LE 원문·SE 원문) + 번역물 2종(SE/AE 최신 베타 · LE 구 한글패치)을 대조해 매칭과 번역을 검증한다. 대부분의 번역은 이 교차검증으로 만들 수 있다. 안 되는 부분은 LE 원문 유지(§5-4). LE 구 한글패치의 번역 텍스트는 결과물에 쓰지 않는다(구조 참고만).

0. **준비**: 기준 베타 zip 다운로드·해제 / LE 원문·SE 원문 확보 / LE 구패치 구조 확인.
1. **원문 파싱**
   - LE 원문 strings → `(LE id → 영어 텍스트)` (파일별)
   - SE 원문 strings → `(SE id → 영어 텍스트)` (파일별)
2. **기준 베타 파싱** — 베타 `strings/` → `(SE id → 한국어 텍스트)`
3. **매칭 테이블 생성** — `LE 원문 텍스트 == SE 원문 텍스트` 인 쌍을 찾아 `LE id ↔ SE id` 매핑.
   - 기준은 **id/해시가 아니라 원문 텍스트 내용**.
   - 실제 데이터로 예외(중복, 공백/대소문자/특수문자 차이, 바뀐 원문)를 확인하고 처리 규칙을 정한다.
   - LE에만 있고 SE에 대응이 없는 항목은 **델타 집합으로 미리 분류**해 두고, 손대지 않는다(→ LE 원문 유지).
4. **문자열 이식**
   - 매칭된 LE id에는 ⇒ 그 SE id의 **기준 베타 번역**을 기록.
   - 매칭 없음(LE 전용 / SE에서 원문이 바뀐 항목) ⇒ **아무것도 하지 않음** → LE 원문 그대로.
   - 베타에서 영어 원문 그대로인 항목 ⇒ LE에서도 원문 유지.
5. **LE 포맷/인코딩 출력** — LE 원문 파일의 구조(헤더·id·순서)를 유지하고 텍스트만 교체, LE에서 읽히는 인코딩으로.
6. **interface/폰트 변환** — 기준 베타의 interface + 폰트를 LE 호환으로 변환해 `dist/interface` 구성. (LE 구패치는 구조 참고만.)
7. **검증(§6 체크리스트)** 후 `dist/` 정리.
8. **배포** — 저장소에 `interface/` `strings/` `README.md` `AGENTS.md` 업로드, `interface`+`strings`만 zip으로 묶어 Release 생성(본문에 베타 링크 + 출처 문구).

---

## 6. 검증 체크리스트 (QA)

- [ ] `dist/` 안에 `interface/` 와 `strings/` 폴더만 있다.
- [ ] `strings/` 파일 세트/이름이 LE 원문 세트와 대응한다 (SE 전용 cc* 파일 등이 섞이지 않음).
- [ ] 모든 LE 스트링이 **(a) 기준 베타 번역** 또는 **(b) LE 원문 그대로** 둘 중 하나다. (그 외 텍스트가 없음)
- [ ] 창작 번역이 없다.
- [ ] LE 구 한글패치의 번역 텍스트가 한 단어도 섞이지 않았다.
- [ ] 기준 베타에서 영어로 남은 스트링은 LE에서도 영어다.
- [ ] 인코딩·폰트(SWF 포함)가 LE에서 실제로 표시되는지 확인 (게임 로드 테스트).
- [ ] 리포지토리에 빌드 스크립트/파이썬 코드/도구가 없다.
- [ ] README·릴리즈에 베타 링크 + "이 한글패치는 [링크]의 한글패치를 이용하여 만든 LE용 한글패치입니다" 문구가 있다.
- [ ] 기준 베타 표기가 실제 사용한 베타와 일치한다.
- [ ] 실제 LE/SE 원문(원본)과 대조 검증했다.

---

## 7. 새 베타가 나왔을 때 (beta 41, 42, … 100 …) — "이거 업데이트해줘"

누군가 이 저장소를 그대로 받아 LLM에게 프로젝트 폴더를 주고 **"이거 업데이트해줘"** 라고 하면, 아래가 바로 실행되어야 한다.

1. `servaltullius/Skyrim_Translator_v6`의 Releases에서 **최신 `kopatch-*` 릴리즈**(zip 자산)를 찾아 다운로드.
2. zip에서 `01-main/Interface/` + `01-main/strings/`만 사용 (나머지 무시 — §2.1).
3. **LE/SE 원문은 고정 자산**이다. 원문은 안 바뀌므로:
   - LE↔SE 원문 매칭 테이블(§5-3)은 그대로 재사용 가능. (매칭 결과를 매번 다시 계산해도 됨)
   - 바뀌는 것은 "기준 베타의 번역"뿐 → §5-2 ~ §5-8 반복.
4. 이전 베타 대비 **추가/변경/삭제된 스트링** 처리:
   - 추가된 번역 → 새 매칭에 반영.
   - 삭제된 번역 → 매칭이 사라지면 자동으로 LE 원문 폴백.
5. **문서·메타 갱신**: README/AGENTS의 "기준 베타" 표기, 릴리즈의 링크/출처 문구를 새 베타로 교체. (예: beta 100 기준이면 링크·태그·zip 이름 모두 100으로)
6. 릴리즈 재생성 (`interface`+`strings` 두 폴더만 압축).

> 핵심: 이 절차는 "특정 베타 전용 일회성 작업"이 아니라 **모든 베타에 재적용 가능한 파이프라인**이어야 한다.

---

## 8. 라이선스/크레딧

- 원본 SE/AE 한글패치(`servaltullius/Skyrim_Translator_v6`)의 라이선스·크레딧을 확인하고 README에 표기한다.
- 필요하면 LICENSE 파일을 추가한다 (리포지토리에 꼭 필요한 최소 파일 예시).
- README에는 원 프로젝트 링크와 기준 베타 링크, 출처 문구(§3 R8)를 반드시 남긴다.
