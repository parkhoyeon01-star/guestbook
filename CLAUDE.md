# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 현재 상태

수업 수강생용 방명록 웹앱이다. STEPS.md 2단계(기능)까지 끝났다. `index.html`은 Supabase에 연결되어 읽기·쓰기가 동작하고, 디자인은 아직 하지 않았다. `public.guestbook` 테이블과 권한은 마이그레이션 `create_guestbook`으로 적용했다. 문서와 대화는 한국어로 한다.

- [PRD.md](PRD.md): 요구사항, 데이터 구조, 권한, 완료 기준의 기준 문서
- [STEPS.md](STEPS.md): 뼈대 → 기능 → 디자인 → 점검 4단계. 한 단계의 "확인"을 모두 통과한 뒤 다음 단계로 넘어가고, 끝낸 항목은 체크한다.

## 명령

빌드, 린트, 테스트 도구는 없다. 패키지 매니저나 빌드 과정을 추가하지 않는다.

```bash
open index.html
```

localhost 주소가 필요할 때(내장 브라우저 확인 등):

```bash
python3 -m http.server 8000
```

이 폴더에서는 `preview_start`로 띄운 서버가 macOS 폴더 접근 권한 오류(`PermissionError`)로 실패한다. 위 서버 명령을 Bash 백그라운드로 실행한다. 화면에서 시험한 글은 원격 DB에 실제로 남는다.

검증은 STEPS.md의 "확인"과 PRD 9장의 완료 기준을 직접 시험하는 방식이다.

## 구조

브라우저의 `index.html` 하나(HTML·CSS·JS)가 `supabase-js`(CDN)로 Supabase의 `public.guestbook` 테이블에 직접 접속한다. 중간 서버와 로그인이 없다.

따라서 **보안 경계는 DB다.** 공개 키는 누구나 볼 수 있으므로 화면의 검사는 우회할 수 있다고 본다.

- 권한: RLS를 켜고, 기본 권한을 모두 REVOKE한 뒤 SELECT와 `name`·`message` 열의 INSERT만 GRANT와 정책으로 허용한다. UPDATE·DELETE는 둘 다 만들지 않는다.
- 입력 규칙(공백만 불가, 길이 제한)은 화면과 DB CHECK 제약 양쪽에 둔다. 한쪽을 바꾸면 다른 쪽과 PRD 3·4장도 맞춘다.
- 사용자 입력은 `textContent`로만 화면에 넣는다. `innerHTML`에 넣지 않는다.
- 코드에는 공개 키(publishable)만 둔다. 비밀 키(secret, service_role)는 쓰지 않는다.

## Supabase

- 프로젝트: `vibe coding day 4`, ID `bjmojysqkpqlvrhabbxu`
- 테이블과 권한 작업은 Supabase 커넥터로 한다. 스키마 변경(DDL)은 `apply_migration`, 조회와 시험은 `execute_sql`을 쓴다.
- 로컬 Supabase 환경은 없다. 변경은 원격 프로젝트에 바로 반영되므로, 먼저 `list_tables`로 현재 상태를 확인한다.
- 권한을 바꾼 뒤에는 `get_advisors`로 보안 점검 결과를 확인한다.
