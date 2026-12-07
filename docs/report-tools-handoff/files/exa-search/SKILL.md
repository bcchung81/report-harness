---
name: exa-search
description: "Exa 웹 검색 API로 최신 자료·뉴스·정책·보도자료·논문·통계를 찾고 원문을 확인한다 — 전역 명령 `exa`(search·contents·answer·find-similar)를 쓴다. 'exa로 조사해'·'exa api 사용'·'exa 검색'·'웹에서 최신 자료 찾아줘'·'관련 뉴스·보도자료 찾아줘'·'정책 동향 조사'·'논문 찾아줘' 같은 요청에 사용한다. Use for web research with Exa: recent sources, news, government policy, papers, 'search with exa', 'use the exa api', find similar pages, fetch page text for verification."
---

# exa-search — Exa 웹 조사

전역 명령 `exa`(`~/.local/bin/exa`, 파이썬3 표준 라이브러리만)로 Exa API를 부른다. 어느 프로젝트·폴더에서든 같은 명령을 쓴다.

## 키

- 읽는 순서: 환경변수 `EXA_API_KEY` → `~/workspace/secrets.env`의 `EXA_API_KEY=` 줄(권한 600).
- **키 값은 절대 출력·로그·보고·커밋에 쓰지 않는다.** `cat secrets.env`, `echo $EXA_API_KEY` 금지. 확인이 필요하면 길이·앞 4자리만.
- 키가 없으면 `exa`가 넣을 위치를 알려 주고 종료 코드 1로 끝난다. 키를 프로젝트 파일·셸 프로필에 복사하지 않는다.

## 명령

```bash
# 검색: 제목·발행일·URL·하이라이트 2개
exa search "공공부문 AI 도입 활용 가이드" -n 5 --since 2026-01-01
exa search "AI 기본법 시행령" --domains korea.kr,msit.go.kr,law.go.kr
exa search "generative AI public sector adoption" --since 2026-01-01 --until 2026-06-30
exa search "질의" --text 3000          # --text 를 주면 본문(최대 N자)도 출력
exa search "질의" --json > result.json # 원본 JSON(가공·저장용)

# 원문 확인: 인용 전에 반드시 본문을 연다
exa contents https://www.mois.go.kr/... --text 7000
exa contents URL1 URL2 --json

# 짧은 사실 질의: 답 + 출처 URL
exa answer "행정안전부 공공부문 AI 도입·활용 가이드 배포일은?"

# 비슷한 페이지(같은 주제의 다른 보도·보고서)
exa find-similar https://www.yna.co.kr/view/... -n 5
```

- 종료 코드: 0 성공 · 1 키 없음 · 2 사용법 오류 · 3 API/네트워크 오류(또는 `contents` 일부 URL 실패). 401 = 키 문제, 402 = 크레딧 부족, 429 = 요청 한도.
- 요청마다 비용이 stderr에 `비용 $…`로 찍힌다. 같은 질의를 반복하지 말고 결과를 `--json`으로 저장해 재사용한다.

## 조사 요령

1. **질의는 자연어 문장·명사구로.** 한국어 자료는 한국어로, 해외 자료는 영어로 따로 검색한다. 공식 명칭(법령명·보고서명·사업명)을 넣으면 정확도가 오른다.
2. **날짜 필터:** 최신 동향은 `--since YYYY-MM-DD`로 기간을 자른다. 발행일이 없는 결과(「날짜 없음」)는 본문에서 날짜를 따로 확인한다.
3. **도메인 필터:** 1차 출처가 필요하면 `--domains`로 좁힌다.
   - 정부·공공: `korea.kr`(정책브리핑), `mois.go.kr`, `msit.go.kr`, `moef.go.kr`, `law.go.kr`, `nia.or.kr`, `kisdi.re.kr`, `kdi.re.kr`, `stat.go.kr`
   - 국회: `assembly.go.kr`, `nars.go.kr`(입법조사처)
   - 해외: `oecd.org`, `oecd-ilibrary.org`, `gov.uk`, `whitehouse.gov`, `europa.eu`
   - 논문: `arxiv.org`, `dbpia.co.kr`, `kci.go.kr`, `scholar.archive.org`
4. **검색 결과 하이라이트만으로 인용하지 않는다.** 숫자·날짜·인용문은 `exa contents URL`로 본문을 열어 확인한 뒤 쓴다. 언론 보도만 있는 사실은 「언론 보도로만 확인」으로 표시하고 원문(보도자료·보고서)을 따로 찾는다.
5. `exa answer`는 빠른 방향 잡기용이다. 답의 근거는 반드시 출처 URL을 열어 확인한다.
6. 결과가 적으면 `-n`을 늘리거나 동의어·영문 질의로 다시 찾고, 좋은 문서를 찾으면 `find-similar`로 넓힌다.

## 보고 형식

조사 결과를 보고할 때는 항목마다 **출처 제목 · 발행일 · URL**을 남긴다. 본문으로 확인한 것과 하이라이트·`answer`로만 본 것을 구분한다.

```
- 행안부, 「공공부문 AI 도입·활용 가이드」 배포(5단계: 기획-예산-계약-구축-운영)
  출처: 행정안전부 보도자료, 2026-06-10, https://www.mois.go.kr/...  [본문 확인]
```
