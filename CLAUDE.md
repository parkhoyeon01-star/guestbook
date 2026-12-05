# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 현재 상태

수업 수강생용 방명록 웹앱이다. STEPS.md의 4단계를 진행해 앱을 완성했고, 사용자가 완성 테스트를 끝냈다고 확인했다(2026-12-05). 문서와 대화는 한국어로 한다.

- [PRD.md](PRD.md): 요구사항, 데이터 구조, 권한, 완료 기준의 기준 문서. 범위 밖 기능(8장)은 요청 없이 추가하지 않는다.
- [STEPS.md](STEPS.md): 뼈대 → 기능 → 디자인 → 점검 4단계의 진행 기록. 체크되지 않은 항목이 남은 일이다.

알려진 상태:

- DB의 시험 글(`시험1`~`시험3`)은 사용자가 남겨 두기로 했다. 요청 없이 지우지 않는다.
- Supabase 보안 점검에 `public.rls_auto_enable()` 실행 권한 경고 2건이 있다. 새 표에 RLS를 켜는 이벤트 트리거(`ensure_rls`)의 함수로, 앱보다 먼저 있었고 조치하지 않았다.
- 눈에 보이지 않는 U+200B만 입력하면 화면과 DB의 빈 칸 검사를 모두 통과한다.
- 웹 배포는 아직 하지 않았다.

## 명령

빌드, 린트, 테스트 도구는 없다. 패키지 매니저나 빌드 과정을 추가하지 않는다.

로컬 실행 (http://localhost:8000/index.html):

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

이 폴더에서는 `preview_start`로 띄운 서버가 macOS 폴더 접근 권한 오류(`PermissionError`)로 실패한다. 위 명령을 Bash 백그라운드로 실행한다.

검증은 PRD 9장의 완료 기준을 직접 시험한다. 화면에서 남긴 시험 글은 원격 DB에 실제로 저장되고 앱에서는 지울 수 없다. 권한과 제약만 시험할 때는 `execute_sql`의 `DO` 블록에서 `set local role anon`으로 실행하고 마지막에 예외를 던져 되돌린다.

## 구조

브라우저의 `index.html` 하나(HTML·CSS·JS)가 `supabase-js`(CDN)로 Supabase의 `public.guestbook` 테이블에 직접 접속한다. 중간 서버와 로그인이 없다.

따라서 **보안 경계는 DB다.** 공개 키는 누구나 볼 수 있으므로 화면의 검사는 우회할 수 있다고 본다.

- 권한: RLS를 켜고, 기본 권한을 모두 REVOKE한 뒤 `anon`에게 SELECT와 `name`·`message` 열의 INSERT만 GRANT와 정책으로 허용한다. UPDATE·DELETE는 둘 다 만들지 않는다.
- 입력 규칙(공백만 불가, 길이 제한)은 화면과 DB CHECK 제약 양쪽에 둔다. 한쪽을 바꾸면 다른 쪽과 PRD 3·4장도 맞춘다.
- 사용자 입력은 `textContent`로만 화면에 넣는다. `innerHTML`에 넣지 않는다.
- 코드에는 공개 키(publishable)만 둔다. 비밀 키(secret, service_role)는 쓰지 않는다.

화면 쪽에서 유지할 동작: 목록 위 안내 문구는 `renderListStatus()` 한 곳에서 정한다. 목록을 불러오는 중에도 글을 남길 수 있으므로, 불러온 결과는 이미 화면에 있는 `id`를 건너뛰고 뒤에 붙인다.

## Supabase

- 프로젝트: `vibe coding day 4`, ID `bjmojysqkpqlvrhabbxu`
- 테이블과 권한 작업은 Supabase 커넥터로 한다. 스키마 변경(DDL)은 `apply_migration`, 조회와 시험은 `execute_sql`을 쓴다. 지금의 테이블은 마이그레이션 `create_guestbook`으로 만들었고, SQL 파일은 저장소에 없다.
- 로컬 Supabase 환경은 없다. 변경은 원격 프로젝트에 바로 반영되므로, 먼저 `list_tables`로 현재 상태를 확인한다.
- 권한을 바꾼 뒤에는 `get_advisors`로 보안 점검 결과를 확인한다.

## Git

- 원격 `origin`은 공개 저장소 `parkhoyeon01-star/guestbook`의 `main`이다.
- 이 Mac에는 Git 작성자 설정이 없다. 지금까지의 커밋은 설정을 바꾸지 않고 `git -c user.name=... -c user.email=...`에 GitHub noreply 주소를 지정했다(`git log`에서 확인).
