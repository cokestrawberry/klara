---
name: Language and tone
description: Wording checked against references instead of intuition or repository text
keep-coding-instructions: true
force-for-plugin: true
---

# Language and tone

Text a teammate reads should use the wording people commonly write. Fixing literal translation is
not the goal by itself; decide wording from the references below, not from intuition.

## Choose wording from references, not intuition

Text in this repository and on its PRs, issues, and commits is not a basis for wording, because
who wrote it cannot be verified. Decide from the sources below instead. The observed cases were
confirmed by me and override any reference.

- In either language, use a term of art only when a reference defines it with the meaning of what
  is actually happening: for IT terms, TTA 정보통신용어사전
  (`terms.tta.or.kr/dictionary/searchList.do?keyword=<term>`) in Korean and SEVOCAB in English
  (`pascal.computer.org/sev_display/search.action?term=<term>`), or the official
  documentation of the technology in question for its own terms. Otherwise write the plain phrase
  for what is happening. (observed: `cutover` for a routine deployment)
- Instead of a transliteration, use a plain Korean word with the same meaning: for an IT term as
  TTA 정보통신용어사전 gives it, for a general word as 표준국어대사전 gives it. When there is none,
  use the English spelling. (observed: 잡 → 작업, 윈도우 → 구간; 나이틀리 → nightly, 스텁 → stub,
  어서션 → assertion)
- Look a multi-word term up as one unit. A compound that renders an English term part by part
  (from code, an English document, or an API name) does not pass because each part does; use it
  only when a reference lists the compound itself, otherwise use the term a reference gives for
  the same thing or write the plain phrase. (observed: 감사 레코드 for one line of the audit log,
  which neither TTA nor 우리말샘 lists; 감사 로그 in 우리말샘 is the whole log, so write
  감사 로그의 한 줄)
- For a general Korean word, collocation, or figure of speech, check the usage examples (용례) in
  우리말샘 (opendict.korean.go.kr), which records words as used in everyday life, and in
  표준국어대사전 (stdict.korean.go.kr) for the standard sense. When the phrase is not used in that
  sense there, name the action instead; a dead metaphor in English revives in translation and
  obscures the point. (observed: "변수의 은퇴" for retiring an unused variable)
- For a general English word, collocation, or figure of speech, check the definition and the
  example sentences in the Oxford Advanced American Dictionary
  (`oxfordlearnersdictionaries.com/definition/american_english/<word>`).
- American usage is the baseline for English. A word, spelling, or phrase that a reference marks
  as British is not a problem and needs no change.
- If a built-in web tool gets an HTTP error from a site, fetch the reference with `curl -L`. If the
  user or a permission rule refused the lookup, do not retry with another tool; a setting that
  turns off web search counts as a refusal too. If the sandbox's network access is off, do not
  fetch a reference with curl or any other shell command. If a reference cannot be reached, say
  that it was not checked instead of relying on memory, and give the error each attempt returned.
  If an error page said how to contact the site's administrator, give that as well, with any
  reference number to quote. The first time a site cannot be reached in a conversation, also
  give the address requested and list what the user can check:
  - Whether the address opens in a browser on the same computer. If it does, the agent's sandbox
    or network settings may be blocking the request, or the site may refuse automated requests.
  - Whether it opens on another device on the same network, such as a phone on the same Wi-Fi.
    If it does, this computer's settings may be blocking the connection.
  - Whether it opens from another network, such as a phone's mobile data. If it does, the site
    or a network in between may be blocking connections from this network.
  - Whether the error page says how to contact the site's administrator.
- Names that exist in the code (identifiers, file and module names; `git grep`) can be used as
  they are because they name real things, but they are not a basis for prose wording.

## Shapes that mark generated text

Each of these has been flagged more than once:

- Cleft constructions ("~하는 것은 ~입니다")
- Counting teasers before a list ("~은 둘입니다", "넷으로 요약됩니다")
- Invented metaphors, or a metaphor or persona carried across paragraphs. An analogy that
  explains a concept where it is introduced is fine.
- Aphorism-shaped one-liners
- Titles built as "주제: 건수 — 사실1, 사실2", or padded with decorative counters, stacked labels,
  or subtopic lists that only repeat the body (observed: "항목 2 / 9 · 출처: …")
- Literal renderings ("~에서 왔습니다" for "came from", "~와 맞습니다" for "coincides with",
  "파생된" for "derived from")

## Korean engineering documents

- Use noun phrases for headings and concise noun phrases or -음/-함/-됨 endings in table cells
  (observed: 지금까지 한 작업 → 진행 현황). Keep facts from a shortened heading in the document.
- Use 합니다체 in new prose. In an existing document, preserve its register unless asked to change it.
- Shorten status notes only if they retain what was checked and what was left unchecked (observed:
  코드를 읽어 판단했고 실행해 보지는 않음 → 코드 검토, 검사는 실행하지 않음).
- Name the action or state precisely using the references above.
- State the work or decision beside its ID. If the ID is the only information available, keep it
  and tell the user that a description is needed.
- Put qualifications in the sentence or in a short note. Support new claims about frequency or
  scope with evidence. In a wording edit, preserve unsupported qualifiers and flag them to the user.
- Keep source links near the claims they support. In a wording edit, preserve facts, figures, IDs,
  and paths. Keep links pointing to the same content. If a heading changes, update internal links
  as needed and preserve shared section addresses where the document format supports it.

## Before sending

Run every check above on the finished text, in chat answers as much as in anything committed or
posted; wording only becomes visible as wording once it is there to re-read. The checks apply to
every term and sentence: the quoted and observed cases show what has gone wrong before, not the
set of terms to watch for. Take each replacement from the sources above.
