# node-express · 35개

[← 목차](Home)

## 2026-12

| 날짜 | 노트 | 태그 | 예제 |
|:---:|:---|:---|:---:|
| 2026-12-11 | [curl은 되는데 iframe에서만 빈 화면인 이유](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-12-11-frame-ancestors-browser-only.md) | `#iframe` `#csp` `#x-frame-options` `#curl` `#browser-security` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/frame-ancestors-browser-only) |
| 2026-12-01 | [503 응답을 받으면 상대 서버로 넘기고 잠시 제외하기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-12-01-passive-failover-on-503.md) | `#failover` `#load-balancing` `#health-check` `#nginx` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/passive-failover-on-503) |
| 2026-12-01 | [export하지 않은 셸 변수는 자식 프로세스에 안 넘어간다](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-12-01-env-export-to-child-process.md) | `#environment` `#child_process` `#docker` `#shell` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/env-export-to-child-process) |
| 2026-12-01 | [쿠키는 포트를 구분하지 않는다](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-12-01-cookie-ignores-port.md) | `#cookie` `#http` `#session` `#port` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/cookie-ignores-port) |

## 2026-11

| 날짜 | 노트 | 태그 | 예제 |
|:---:|:---|:---|:---:|
| 2026-11-30 | [네트워크 저장소 무응답과 Node 이벤트 루프 정리](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-30-hung-network-storage-blocks-node.md) | `#nfs` `#event-loop` `#fs` `#timeout` `#hard-mount` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/hung-network-storage-blocks-node) |
| 2026-11-30 | [host 네트워크에서 인스턴스별 포트 범위 겹침](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-30-host-network-port-range-overlap.md) | `#docker` `#port` `#network-mode-host` `#eaddrinuse` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/host-network-port-range-overlap) |
| 2026-11-20 | [git add -p로 한 파일의 변경을 나눠 커밋](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-20-git-add-patch-split-commit.md) | `#git` `#add-patch` `#hunk` `#commit` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/git-add-patch-split-commit) |
| 2026-11-18 | [내용이 같으면 생성 파일을 다시 쓰지 않기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-18-write-file-only-if-changed.md) | `#fs` `#build` `#mtime` `#idempotent` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/write-file-only-if-changed) |
| 2026-11-11 | [ejs에서 넘기지 않은 변수는 locals로 확인하기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-11-ejs-undefined-variable-locals.md) | `#ejs` `#express` `#template` `#locals` `#res.render` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/ejs-undefined-variable-locals) |
| 2026-11-10 | [npm audit fix가 하는 일과 lock 파일의 역할](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-10-npm-audit-fix-within-range-and-lock.md) | `#npm` `#audit` `#package-lock` `#semver` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/npm-audit-fix-within-range-and-lock) |
| 2026-11-10 | [createCipher 제거 후 기존 암호문 호환 유지](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-10-legacy-cipher-evp-bytes-to-key.md) | `#node` `#crypto` `#createCipher` `#migration` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/legacy-cipher-evp-bytes-to-key) |
| 2026-11-04 | [정적 파일은 세션 미들웨어보다 앞에 두기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-04-static-before-session-middleware.md) | `#express` `#session` `#middleware` `#static` `#performance` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/static-before-session-middleware) |
| 2026-11-04 | [서버 데이터를 script에 심을 때 JSON 이스케이프](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-04-server-data-injection-script-json.md) | `#ejs` `#xss` `#ssr` `#script-injection` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/server-data-injection-script-json) |
| 2026-11-04 | [reset --soft로 커밋 합치고 force-with-lease로 올리기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-04-git-squash-reset-soft-force-with-lease.md) | `#git` `#squash` `#reset` `#force-with-lease` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/git-squash-reset-soft-force-with-lease) |
| 2026-11-04 | [종료 코드 0이어도 실패일 수 있는 자식 프로세스](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-04-exit-zero-error-result-fallback.md) | `#child-process` `#exit-code` `#session-resume` `#retry` `#error-handling` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/exit-zero-error-result-fallback) |
| 2026-11-03 | [저장 직전에 디스크를 다시 읽어 덮어쓰기 막기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-03-save-if-unchanged-on-disk.md) | `#file` `#lost-update` `#hash` `#optimistic-check` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/save-if-unchanged-on-disk) |
| 2026-11-03 | [리다이렉트를 따라가지 않고 서버 분배 측정하기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-03-redirect-manual-for-load-measure.md) | `#redirect` `#load-test` `#fetch` `#k6` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/redirect-manual-for-load-measure) |
| 2026-11-03 | [나가는 HTTP 호출을 라우터에서 클라이언트로 분리](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-03-outbound-client-separate-from-router.md) | `#layering` `#http-client` `#testing` `#dependency-injection` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/outbound-client-separate-from-router) |
| 2026-11-02 | [함수 이름을 바꾼 뒤 try/catch에 가려진 ReferenceError](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-11-02-swallowed-reference-error-after-rename.md) | `#node` `#try-catch` `#refactoring` `#reference-error` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/swallowed-reference-error-after-rename) |

## 2026-10

| 날짜 | 노트 | 태그 | 예제 |
|:---:|:---|:---|:---:|
| 2026-10-29 | [rolling 세션으로 브라우저 종료 후 유휴 만료](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-29-rolling-session-idle-expiry.md) | `#session` `#cookie` `#rolling` `#maxAge` `#express-session` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/rolling-session-idle-expiry) |
| 2026-10-29 | [로그인 후 배정 서버를 직접 물어 리다이렉트 한 번으로](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-29-login-redirect-single-hop.md) | `#redirect` `#login` `#load-balancing` `#fallback` `#timeout` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/login-redirect-single-hop) |
| 2026-10-29 | [cherry-pick과 merge로 커밋 옮기기 개념 정리](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-29-git-cherry-pick-vs-merge-concepts.md) | `#git` `#cherry-pick` `#merge` `#squash` `#author` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/git-cherry-pick-vs-merge) |
| 2026-10-28 | [허용 루트 밖 경로를 막는 경로 검사](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-28-path-root-containment-check.md) | `#path-traversal` `#realpath` `#security` `#node` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/path-root-containment-check) |
| 2026-10-28 | [임시 파일에 쓰고 rename하는 원자적 저장](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-28-atomic-write-temp-rename.md) | `#fs` `#atomic-write` `#rename` `#node` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/atomic-write-temp-rename) |
| 2026-10-22 | [SockJS /info 사전 요청과 프록시 경로 prefix](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-22-sockjs-info-request-and-proxy-prefix.md) | `#sockjs` `#websocket` `#nginx` `#reverse-proxy` `#proxy_pass` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/sockjs-info-request-and-proxy-prefix) |
| 2026-10-22 | [express-session의 sid 생성 방식과 genid](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-22-session-id-generation-genid.md) | `#express-session` `#sid` `#crypto` `#genid` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/session-id-generation-genid) |
| 2026-10-21 | [세션 스토어의 콜백은 선택값으로 받기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-21-optional-callback-in-session-store.md) | `#express-session` `#session-store` `#callback` `#TypeError` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/optional-callback-in-session-store) |
| 2026-10-20 | [응답이 오지 않는 실패는 타임아웃으로 잡기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-20-reply-timeout-for-silent-failure.md) | `#timeout` `#promise` `#error-handling` `#websocket` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/reply-timeout-for-silent-failure) |
| 2026-10-19 | [express.static의 기본 캐시 헤더와 maxAge](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-19-static-cache-headers-maxage.md) | `#express` `#static` `#cache-control` `#etag` `#304` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/static-cache-headers-maxage) |
| 2026-10-14 | [multipart 업로드는 폼 필드를 파일보다 앞에 두기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-14-multipart-field-order.md) | `#multipart` `#multer` `#file-upload` `#express` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/multipart-field-order) |
| 2026-10-13 | [IP 허용 목록은 설정이 없으면 전부 막기](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-13-ip-allowlist-fail-closed.md) | `#express` `#security` `#allowlist` `#fail-closed` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/ip-allowlist-fail-closed) |
| 2026-10-07 | [서명된 sid 쿠키로 req.session이 복원되는 원리](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-07-signed-session-cookie.md) | `#session` `#cookie` `#hmac` `#express-session` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/signed-session-cookie) |
| 2026-10-07 | [의존 서비스 장애(503)와 업무상 빈 결과(200)의 응답 구분](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-07-dependency-failure-vs-empty-result.md) | `#http-status` `#retry` `#error-handling` `#express` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/dependency-failure-vs-empty-result) |
| 2026-10-02 | [서버 세션과 JWT의 강제 로그아웃 차이](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-10-02-session-vs-jwt-force-logout.md) | `#jwt` `#session` `#auth` `#revocation` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/session-vs-jwt-force-logout) |

## 2026-09

| 날짜 | 노트 | 태그 | 예제 |
|:---:|:---|:---|:---:|
| 2026-09-30 | [Express 라우트를 앱 팩토리로 분리해 테스트](https://github.com/CINY4612/work-study/blob/main/studyNote/node-express/2026-09-30-app-factory-test.md) | `#express` `#test` | [예제 보기](https://github.com/CINY4612/work-study/tree/main/example/node-express/health-route) |

