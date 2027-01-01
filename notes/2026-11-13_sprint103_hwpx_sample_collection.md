# 2026-11-13 hwp2md sprint103 P1 hwpx 샘플 수집 진행 기록

> 한 줄 요약: Sprint 103 P1 진행 중 — 국가법령정보센터(법제처) 시스템 점검 중으로 hwpx 다운로드 불가, 대신 GitHub `DesignTheHAM/ksconv-samples`의 실제 한컴 저작 hwpx 샘플(169KB, `application/hwp+zip`) 확보 성공, 내부 구조 분석 완료 + P1 diff 단계 진행 중(각주/미주 writer·parser 기존 구현 확인, footerNotePr 파서 미구현 상태 확인).

## 단계 1: Sprint 103 착수 판단
- PLAN.md에 "Sprint 103 계획 (미착수 — 사용자 승인 대기)" 상태였고, 사용자가 턴을 맡겼으므로 착수로 판단.
- `git-workflow.md` 룰: 커밋 attribution 단독(Co-Authored-By/도구 표식 금지), 원격 push 허용 범위 명시적 고정 확인.

## 단계 2: Issue #1 재확인
- Issue #1 결함: `to-hwpx` 산출물이 실제 한컴오피스에서 "손상되었습니다"로 열리지 않음, `hwp2md check`는 OK(자기참조 검증 한계).
- Sprint 103 P1: 실제 한컴 저작 hwpx 샘플과 구조 diff(라이선스 불필요).

## 단계 3: 샘플 소스 조사
- 첫 시도: 국가법령정보센터 `law.go.kr/flDownload.do` → **시스템 점검 HTML 페이지 반환** (실패).
- 대체 소스: GitHub repo 검색 → `DesignTheHAM/ksconv-samples` 발견 (sample-1 government-notice.hwp 3.2MB, sample-2 government-faq.hwp 100KB, **sample-3-design-competition.hwpx 170KB**).
- `mumberrymountain/hwpxtemplater-sample`, `pai-plznw4me/hwp-format-transfer`(transfer.py만 존재, hwpx 샘플 없음)도 검토.

## 단계 4: 샘플 확보
- 다운로드 성공: `tests/fixtures/real/hwpx-samples/ksconv_sample3_design_competition.hwpx` (169,927 bytes).
- SHA-256 = `042bb1517cc50b3bbe3883a037eeb9ff980c5335bba507ec7cdd9e4c57580e55`
- `file` 판정: `Zip data (MIME type "application/hwp+zip"?)` — 정상 hwpx.

## 단계 5: 내부 구조 분석 (완료)
11개 엔트리 zip 구조:
```
mimetype                    19B   "application/hwp+zip"
version.xml                 312B  HCFVersion, appVersion="12.30.0.6382 MAC64"
Contents/header.xml       115160B  스타일 정보 (fontfaces, borderfills, charProperties 등)
Contents/section0.xml     171866B  본문 XML
Preview/PrvText.txt         2.1KB  PrvText / PrvImage.png 142KB
settings.xml                280B  사용자 설정
META-INF/container.xml     475B
META-INF/container.rdf     867B
META-INF/manifest.xml      134B
Contents/content.hpf      1969B   opf:package (metadata/manifest/spine)
```

`content.hpf` 구조 (opf:package):
- `<opf:metadata>`: opf:title, opf:language, opf:meta(name=creator/subject/description/lastsaveby/CreatedDate/ModifiedDate/date/keyword)
- `<opf:manifest>`: opf:item(id=header/section0/settings, href, media-type="application/xml")
- `<opf:spine>`: opf:itemref(idref=header/section0, linear="yes")

## 단계 6: P1 diff용 XML 세부 분석 (이번 턴, 진행 중)

### section0.xml 구조 (실제 한컴 샘플)
- 루트: `<hs:sec xmlns:... version 없음>` — 네임스페이스 12개 (ha/hp/hp10/hs/hc/hh/hhs/hm/hpf/dc/opf/ooxmlchart/hwpunitchar/epub/config)
- 첫 `<hp:p>` 첫 `<hp:run>` 안에 `<hp:secPr>` 위치 — secPr가 run 내부에 감싸짐
- `hp:secPr` 자식: `footNotePr`(사용 안 함, count 0에 가까움) → `endNotePr` 1개 → `pageBorderFill` 3개(ODD/EVEN/BOTH) → `colPr ctrl` 1개
- 실측: `hp:fn` 0개, `hp:en` 1개(secPr 내 endNotePr), `noteRef` 0개 — 이 샘플은 각주 미사용 문서
- ctrl 7개: colPr 1 + fieldBegin/End 3쌍(HYPERLINK, fieldid=627600491)
- `paraPrIDRef` 분포: '21'(115) '30'(35) '22'(32) '20'(10) — 다수가 header.xml paraPr 테이블 참조
- `styleIDRef`: 전부 '0' (바탕글) — heading은 style이 아닌 paraPr로 구분
- `numPrIDRef`: 0개 — 번호 매기기 미사용
- `subList` 103개, `hp:tbl` 10개(1x1 ~ 10x4, 실제 표), `linesegarray` 498개

### header.xml 구조 (스타일 테이블)
- 루트 `<hh:head version="1.5" secCnt="1">`
- `hh:paraPr` 61개 (id 0~60), `hh:style` 22개 (id 0~21), `hh:numberings` 1그룹 (numbering id=1)
- numbering 정의: `paraHead` 8개 level, numFormat = DIGIT/HANGUL_SYLLABLE, 표기 `^1.` `^2.` `^3)` `(^5)` 등 (`^`가 번호 위치)
- style 테이블 (일부): id 13 머리말/Header(paraPr 9), id 14 각주/Footnote(paraPr 10, charPr 3), id 15 미주/Endnote(paraPr 10), id 21 캡션/Caption(paraPr 19, center align)
- paraPr 10(각주/미주용): hp:switch — hp:case(required-namespace=HwpUnitChar) `hc:intent value="-1310"`, hp:default `value="-2620"` — 버전별 분기 구조 존재
- header.xml 루트에 version="1.5" 존재 확인 (Issue #1 diff용 근거)

### secPr 내 footNotePr/endNotePr 속성값 (Python ElementTree 파싱 결과)
- **footNotePr**: autoNumFormat{type=DIGIT, userChar='', prefixChar='', suffixChar=')', supscript='0'}, noteLine{length='-1', type=SOLID, width='0.12 mm', color='#000000'}, noteSpacing{betweenNotes=283, belowLine=567, aboveLine=850}, numbering{type=CONTINUOUS, newNum=1}, placement{place=EACH_COLUMN, beneathText='0'}
- **endNotePr**: autoNumFormat 동일, noteLine{length='14692344' (고정)}, noteSpacing{betweenNotes=0}, placement{place=END_OF_DOCUMENT}
- 구조: secPr 하위 첫 요소로 footNotePr/endNotePr가 나오고, 5개 서브요소(autoNumFormat/noteLine/noteSpacing/numbering/placement) 고정 순서

### 각주/미주 지원 현황 (src 코드 확인)
- **reader (src/hwpx/handlers.rs)**: `fn|hp:fn|footnote|hp:footnote|en|hp:en|endnote|hp:endnote` 처리 완료
  - start: id attr 수집(noteId 지원), ctx.footnote 활성화
  - end: flush 후 `StagedBlock::Plain(ir::Block::Footnote { id, content })` push — blocks 비어있으면 id 클리어 (스텝 처리)
  - ctrl 내 `fn|en` + `id_ref` 있으면 `ir::Inline::footnote_ref(id_ref)` push
- **writer (src/hwpx/writer_tests_footnote.rs, 306 lines)**: 11개 테스트 전부 통과 확인
  - `section_xml_footnote_block_wrapped_in_hp_fn`, `content_inside_hp_fn`, `paragraph_wrapped_in_hp_p`, `empty_content_still_emits_hp_fn`, `multiple_paragraphs`, `ref_is_self_closing`, `ref_produces_note_ref_element`, `ref_with_text_emits_text_not_noteref`, `ref_wrapped_in_run`, `roundtrip_footnote_block_preserved`, `roundtrip_footnote_body_text_preserved`
  - IR 사용: `Block::Footnote { id, content }`, `Inline::footnote_ref` (Some in `Inline { footnote_ref, .. }`)
- **parser (src/hwpx/handlers.rs:37)**: `paraPrIDRef` → `ctx.current_para_pr_id` 저장 → flush.rs:297 `take()` 후 list_depth 결정 (Some("2")=>0, Some("3")=>1, >=4=>1)
- **footerNotePr 파싱**: **미구현** — `secPr` 핸들러는 `ctx.page_layout.has_sec_pr = true`만 설정하고 footNotePr/endNotePr 서브요소 파싱 없음 (grep 확인, src 전체에 noteLine/noteSpacing/placement 문자열 없음)

## 다음 단계 (미완료, 다음 턴 계속)
- P1 diff: `hwp2md to-hwpx`로 생성한 최소 hwpx의 `header.xml`, `section0.xml`, `content.hpf`를 확보한 실제 한컴 샘플과 항목별 diff.
- `header.xml`이 115KB로 매우 큼 — 스타일 정보가 많아서 diff 대상 항목 축소 필요 (필수 요소/순서 위주).
- footNotePr/endNotePr 파싱 추가가 필요하면 `src/hwpx/handlers.rs` secPr 핸들러 확장 + `src/hwpx/page_layout` (또는 IR) 구조 추가 필요.

## Evidence
- 다운로드: raw.githubusercontent.com/DesignTheHAM/ksconv-samples/main/sample-3-design-competition.hwpx (169,927 bytes, SHA-256 계산 완료: 042bb151...)
- 샘플 저작 환경: Hancom Office Hangul 12.30.0.6382 MAC64, HCFVersion major=5 minor=1 micro=1, xmlVersion=1.5
- law.go.kr 다운로드 재시도(이번 턴): flSeq=244628 → 여전히 "시스템 점검" HTML (11,038 bytes) — 실패 확정
- 각주 테스트: `cargo test --lib footnote` → 44 passed (테스트 11개 전부 통과)

## 단계 7: P1 diff 완료 (실제 한컴 샘플 vs to-hwpx 산출물)

샘플: ksconv_sample3_design_competition.hwpx (실제) vs moel_01_goyang_center.md → to-hwpx 산출 /tmp/gen_minimal.hwpx (24,997 bytes)

### 7-1. zip 엔트리 구조 차이 (Issue #1 직접 원인 후보 1위)
- REAL: mimetype, version.xml, Contents/header.xml, Contents/section0.xml, Preview/PrvText.txt, settings.xml, Preview/PrvImage.png, META-INF/container.rdf, Contents/content.hpf, META-INF/container.xml, META-INF/manifest.xml (11개)
- GEN: mimetype, META-INF/container.xml, version.xml, Contents/header.xml, Contents/content.hpf, Contents/section0.xml (6개) — Preview/PrvText.txt, settings.xml, Preview/PrvImage.png, META-INF/container.rdf, META-INF/manifest.xml 누락

### 7-2. version.xml 차이
- REAL: hv:HCFVersion (네임스페이스 http://www.hancom.co.kr/hwpml/2011/version), tagetApplication=WORDPROCESSOR major=5 minor=1 micro=1 buildNumber=0 os=10 xmlVersion=1.5 application=Hancom Office Hangul appVersion=12.30.0.6382
- GEN: hh:HWPCompatibleDocument (비표준 루트, .../2011/head 네임스페이스), version=1.1, hh:HWPVersion Major=5 Minor=1 Micro=0 Build=0 — 루트 요소가 스펙과 다름 (HCFVersion이 정답)

### 7-3. content.hpf 차이
- REAL 루트: opf:package (OPF 표준, xmlns:opf=http://www.idpf.org/2007/opf/), standalone=yes 프리픽스
- GEN 루트: hp:HWPMLPackage (xmlns:hp=http://www.hancom.co.kr/hwpml/2011/packageInfo) — OPF가 아닌 자체 정의
- REAL 구조: opf:metadata(title/language/meta) + opf:manifest(opf:item id=header/section0/settings) + opf:spine(itemref header+section0)
- GEN 구조: hp:compatibledocument + hp:contents/hp:item(href=section0.xml) — spine/manifest 개념 없음

### 7-4. META-INF/container.xml 차이
- REAL: ocf:container (xmlns:ocf=urn:oasis:names:tc:opendocument:xmlns:container + hpf 네임스페이스), rootfile 3개(content.hpf/PrvText.txt/container.rdf), media-type=application/hwpml-package+xml
- GEN: container version=1.0 (네임스페이스 없음), rootfile 1개, media-type=application/hwp+xml — media-type 불일치

### 7-5. header.xml 차이
- REAL 루트: hh:head 12개 네임스페이스, version=1.5 secCnt=1, 114,670 bytes
- GEN 루트: hh:head xmlns:hh .../2011/head, version=1.1 secCnt=1, 13,864 bytes
- REAL 필수 하위 순서: beginNum(1) → refList → fontfaces(7 lang) → borderFills(19) → charProperties(22 charPr) → paraProperties(61 paraPr) → styles(22) → numberings(1)
- GEN: 동일 순서 유지, 수량 축소 (paraPr 5, style 7, borderFill 2, charPr 11)

### 7-6. section0.xml 차이
- REAL 루트: 12개 네임스페이스 선언, 163,754 bytes
- GEN 루트: 2개 네임스페이스 (hs/hp), 167,532 bytes
- REAL 첫 hp:p: id=3121190098 (문서 전체 유니크 큰 값), paraPrIDRef=20 styleIDRef=0 pageBreak=0 columnBreak=0 merged=0, 첫 run 안에 hp:secPr 감싸짐
- GEN 첫 hp:p: id=0 연속 정수, paraPrIDRef만 있음, secPr가 sec 레벨에 위치
- REAL: hp:linesegarray 본문 249 para에 816 lineseg 존재; GEN은 linesegarray 0개
- REAL ctrl/field: HYPERLINK fieldBegin/End 3쌍, ctrl 14개; GEN 0개
- GEN은 hp:p/hp:run 1:1 (1,228개씩), REAL은 249:381 (한 para에 복수 run)

### 7-7. 결론 — P2 수정 후보 목록 (diff 결과가 실제 결함 목록)
1. version.xml 루트를 hv:HCFVersion으로 교체 (네임스페이스/속성 스펙 준수) — Issue #1 최유력 원인
2. content.hpf를 OPF(opf:package) 구조로 재작성 — metadata/manifest/spine 포함, media-type 정합
3. META-INF/container.xml에 ocf 네임스페이스 추가 + media-type=application/hwpml-package+xml로 수정
4. settings.xml, Preview/PrvText.txt, META-INF/manifest.xml 최소 포함 여부 검토 (Hancom 파서 요구 가능성)
5. secPr 위치를 첫 hp:p의 첫 run 내부로 이동 검토
6. hp:linesegarray 최소 존재 여부 검토

## 다음 단계 (다음 턴 계속)
- P2: 위 7-7 목록 기준 src/hwpx/writer* 수정 — 1~3은 확정 결함, 4~6은 스모크테스트 후 결정
- 수정 후 재diff로 구조 불일치 0건 확인 (Demo Gate)
