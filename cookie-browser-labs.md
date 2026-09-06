# 실제 브라우저의 쿠키·CORS 실습

상위 문서: [브라우저 보안](browser-security) · 실행 목록: [실습과 검증](security-labs)

## 질문과 환경

같은 site이면 fetch가 쿠키를 보내는가? CORS 오류가 보이면 상태 변경도 없었는가? HttpOnly 쿠키는 JavaScript 요청에 붙지 않는가? 이 세 질문을 브라우저와 서버의 기록을 대조해 확인한다.

2026-09-06 Windows의 Chromium 계열 브라우저에서 실행했다. User-Agent의 Chrome 버전 표시는 `152.0.0.0`이다. Python 3.13.8 표준 라이브러리 HTTP 서버 두 개와 브라우저 페이지를 사용하며 Spring·JWT·실제 계정은 사용하지 않는다. 버튼 검사 9개 통과와 링크 이동 요청 1건을 별도로 확인했다.

| 주소 | 시작 페이지와의 관계 | 역할 |
| --- | --- | --- |
| `http://localhost:18880` | same-origin | 화면과 감사 로그 |
| `http://localhost:18881` | cross-origin, same-site | 포트 차이와 credentials 비교 |
| `http://127.0.0.1:18881` | cross-site | fetch와 최상위 링크 이동 비교 |

각 host에 `wiki_lab_lax`, `wiki_lab_strict`를 발급한다. 두 쿠키는 Path=/, HttpOnly, Max-Age=600이며 SameSite만 Lax·Strict로 다르다. Domain을 생략한 host-only 쿠키이고 쿠키 범위에 포트는 포함되지 않으므로 localhost:18881에서 발급한 쿠키가 localhost:18880 요청에도 붙는다. 로컬 HTTP에서 실행하기 위해 Secure는 사용하지 않았다. HTTPS 배포 정책 예제가 아니다. [쿠키 속성 정의](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie).

## 실제 관찰

| 검사 | 조건 | 관찰 |
| --- | --- | --- |
| 1 | same-origin fetch, 기본 credentials | Lax·Strict 모두 전송 |
| 2 | same-site 다른 포트, 기본 credentials | 둘 다 미전송 |
| 3 | 같은 목적지, credentials=omit | 둘 다 미전송 |
| 4 | 같은 목적지, credentials=include | 둘 다 전송 |
| 5 | 다른 site fetch, include | 둘 다 미전송 |
| 6 | document.cookie | 실험 HttpOnly 쿠키를 읽지 못함 |
| 7 | 허용 CORS 헤더 없는 단순 POST | fetch 거절, 쿠키 전송, 서버 변경 횟수 1 |
| 8 | X-Lab 헤더 추가, preflight 허용 헤더 없음 | OPTIONS만 도착, POST 없음, 변경 횟수 1 유지 |
| 9 | X-Lab 헤더 추가, preflight 허용 | OPTIONS 후 POST, 쿠키 전송, 변경 횟수 2 |
| 추가 이동 | localhost 화면에서 127.0.0.1 링크 클릭 | cross-site GET에 Lax만 전송, Strict 미전송 |

두 OPTIONS 요청에는 실험 쿠키가 없었다. 서버 기록의 `Sec-Fetch-Site`는 앞의 세 주소 관계에 따라 same-origin·same-site·cross-site를 나타냈다. 이 헤더는 관찰을 보조하며 서버 인증을 대체하지 않는다.

### credentials와 SameSite는 함께 적용된다

fetch의 기본 credentials는 same-origin이다. 그래서 site가 같아도 포트가 다르면 기본 설정으로 쿠키가 전송되지 않았다. include로 바꾸었을 때 같은 site 쿠키가 붙었다. include는 SameSite 제한을 해제하는 명령이 아니다. [Request.credentials](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials), [Fetch credentials mode](https://fetch.spec.whatwg.org/#concept-request-credentials-mode).

다른 site fetch의 미전송 결과만으로 브라우저의 모든 third-party cookie 정책을 분리해 증명한 것은 아니다. 이번에는 해당 설정을 변경하지 않았다. 반면 같은 목적지로 링크를 클릭했을 때 Lax만 붙는 것을 추가 관찰해, fetch와 최상위 안전 메서드 이동을 구분했다. 주소창에 URL을 직접 입력하는 실험으로 이 링크 이동을 대체하지 않는다. [SameSite의 요청 조건](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#samesitesamesite-value).

### 응답 접근 거절과 서버 실행은 별개다

실험 서버의 `cors=deny`는 요청을 거절하는 기능이 아니라 허용 CORS 응답 헤더를 생략하는 기능이다. 단순 POST 처리기는 그대로 카운터를 올린다. 브라우저의 fetch는 실패했지만 서버 감사 기록에는 쿠키가 있는 POST와 변경 횟수 1이 남았다. 반대로 X-Lab 헤더로 preflight가 필요해진 요청은 OPTIONS 허용 조건이 충족되지 않으면 실제 POST가 발생하지 않았다. [Fetch CORS 프로토콜](https://fetch.spec.whatwg.org/#http-cors-protocol).

[Spring 서버 실습](csrf-cors-labs)의 미허용 origin 403은 Spring CORS 처리기가 서버에서 요청을 거절한 결과다. 이번 단순 POST와 모순되지 않는다. 응답 헤더를 생략하는 서버와 요청 실행 전에 거절하는 서버의 차이다. 또한 origin이 허용되더라도 인증·인가·CSRF 정책은 별도로 검사해야 한다.

### HttpOnly는 요청 생성을 막지 않는다

스크립트로 실험 쿠키를 읽지 못했지만 같은 origin 및 include를 사용한 같은 site 요청에는 두 쿠키가 붙었다. 따라서 HttpOnly만으로 CSRF나 XSS의 모든 영향을 막는다고 결론 내릴 수 없다. [HttpOnly 설명](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie#httponly).

## 재현 순서

아래 전체 코드를 빈 폴더의 `server.py`로 저장하고 `python server.py`를 실행한다. 서버는 127.0.0.1의 18880·18881 포트에만 바인딩한다. 한 실행에서는 버튼을 한 번만 누른다. 재검사는 서버를 재시작해 카운터를 0으로 되돌린 뒤 쿠키를 다시 발급한다.

1. 브라우저에서 `http://localhost:18881/seed`를 열어 localhost 쿠키를 발급한다.
2. `http://127.0.0.1:18881/seed`를 열어 다른 host 쿠키도 발급한다.
3. Open lab 링크로 `http://localhost:18880/`에 이동한다. 쿠키 유효기간인 10분 안에 진행한다.
4. Run browser checks를 한 번 누르고 `ALL 9 CHECKS PASSED`를 확인한다.
5. 같은 화면의 Cross-site top-level GET 링크를 클릭한다. 서버 events.json의 top-level 항목에서 lax=true, strict=false, secFetchSite=cross-site를 확인한다. 이번 브라우저는 직접 열린 JSON 응답을 표시하지 않았으므로 요청 도착과 쿠키는 서버 기록으로 대조했다.
6. 서버 폴더의 report.json과 events.json을 비교한다. report는 버튼 실행 당시의 기록이고 events에는 뒤의 링크 이동도 추가된다.
7. 두 host의 `/clear`를 각각 열어 실험 쿠키를 지운 뒤 터미널에서 Ctrl+C로 종료한다.

실패 시 화면의 첫 실패 항목과 서버 이벤트를 비교한다. seed 누락·유효기간 경과·버튼 재클릭·브라우저 쿠키 정책·다른 프로그램의 포트 사용부터 확인한다. 성공 문구만 복사하지 말고 실제 Cookie 존재 여부와 OPTIONS/POST 기록을 함께 확인한다.

## 실행한 전체 코드

서버는 실험 쿠키의 존재 여부만 기록한다. `/change`는 CORS와 요청 실행을 분리해서 보이기 위한 로컬 카운터이며 실제 서비스의 보안 처리기를 구현하지 않는다.

```python
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs
from http.cookies import SimpleCookie
from pathlib import Path
import json, threading

ROOT = Path(__file__).resolve().parent
LOCK = threading.Lock()
EVENTS = []
CHANGES = 0
COOKIE_NAMES = ('wiki_lab_lax', 'wiki_lab_strict')

HTML = r'''<!doctype html><meta charset="utf-8">
<title>Cookie browser lab</title>
<style>body{font:16px system-ui;max-width:1000px;margin:40px auto}button,a{margin:8px}pre{white-space:pre-wrap;background:#f1f5f9;padding:20px}</style>
<h1>Cookie browser lab</h1>
<p>Local HTTP experiment. No application credentials.</p>
<button id="run">Run browser checks</button>
<a href="http://127.0.0.1:18881/echo?case=top-level">Cross-site top-level GET</a>
<pre id="results">Ready</pre><pre id="metadata"></pre>
<script>
const view=document.querySelector('#results');
document.querySelector('#metadata').textContent=navigator.userAgent;
document.querySelector('#run').onclick=async()=>{
  const results=[];
  function check(name,condition,details){
    results.push({name,passed:!!condition,details});
    view.textContent=JSON.stringify(results,null,2);
    if(!condition) throw new Error(name);
  }
  const api='http://localhost:18881';
  try {
    let r=await fetch('/echo?case=same-origin'); let data=await r.json();
    check('same-origin-default',data.lax&&data.strict,data);
    r=await fetch(api+'/echo?case=same-site-default'); data=await r.json();
    check('same-site-default-omits',!data.lax&&!data.strict,data);
    r=await fetch(api+'/echo?case=same-site-omit',{credentials:'omit'}); data=await r.json();
    check('same-site-omit',!data.lax&&!data.strict,data);
    r=await fetch(api+'/echo?case=same-site-include',{credentials:'include'}); data=await r.json();
    check('same-site-include',data.lax&&data.strict,data);
    r=await fetch('http://127.0.0.1:18881/echo?case=cross-site-include',{credentials:'include'}); data=await r.json();
    check('cross-site-fetch-omits',!data.lax&&!data.strict,data);
    check('httpOnly-not-readable',!document.cookie.includes('wiki_lab_'),{readableLabCookie:false});
    let failed=false;
    try {await fetch(api+'/change?case=simple-denied&cors=deny',{
      method:'POST',credentials:'include',headers:{'Content-Type':'text/plain'},body:'change'});}catch(e){failed=true;}
    let audit=await (await fetch('/audit')).json();
    check('cors-denied-simple-post-arrived',failed&&audit.changes===1,
      {fetchRejected:failed,changes:audit.changes});
    failed=false;
    try {await fetch(api+'/change?case=preflight-denied&cors=deny',{
      method:'POST',credentials:'include',headers:{'X-Lab':'one'},body:'change'});}catch(e){failed=true;}
    audit=await (await fetch('/audit')).json();
    check('denied-preflight-stops-post',failed&&audit.changes===1&&
      audit.events.some(e=>e.case==='preflight-denied'&&e.method==='OPTIONS')&&
      !audit.events.some(e=>e.case==='preflight-denied'&&e.method==='POST'),
      {fetchRejected:failed,changes:audit.changes});
    r=await fetch(api+'/change?case=preflight-allowed',{
      method:'POST',credentials:'include',headers:{'X-Lab':'one'},body:'change'});
    data=await r.json(); audit=await (await fetch('/audit')).json();
    check('allowed-preflight-sends-post',data.changes===2&&
      audit.events.some(e=>e.case==='preflight-allowed'&&e.method==='OPTIONS'),data);
    const report={userAgent:navigator.userAgent,origin:location.origin,results,audit};
    await fetch('/report',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(report)});
    view.textContent+='\nALL '+results.length+' CHECKS PASSED';
  }catch(e){view.textContent+='\nFAILED: '+e;}
};
</script>'''

class Handler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args): pass
    def info(self):
        cookies = SimpleCookie()
        try: cookies.load(self.headers.get('Cookie', ''))
        except Exception: pass
        q = parse_qs(urlparse(self.path).query)
        return {'case':q.get('case',[''])[0], 'method':self.command,
                'host':self.headers.get('Host'), 'origin':self.headers.get('Origin'),
                'lax':COOKIE_NAMES[0] in cookies, 'strict':COOKIE_NAMES[1] in cookies,
                'secFetchSite':self.headers.get('Sec-Fetch-Site')}
    def record(self):
        entry=self.info()
        with LOCK: EVENTS.append(entry)
        (ROOT/'events.json').write_text(json.dumps(EVENTS,indent=2),encoding='utf-8')
        return entry
    def reply(self, body, status=200, html=False, extra=()):
        data=body.encode() if isinstance(body,str) else json.dumps(body).encode()
        self.send_response(status)
        self.send_header('Content-Type','text/html; charset=utf-8' if html else 'application/json')
        self.send_header('Cache-Control','no-store')
        q=parse_qs(urlparse(self.path).query)
        origin=self.headers.get('Origin')
        if q.get('cors')!=['deny'] and origin in ('http://localhost:18880','http://127.0.0.1:18880'):
            self.send_header('Access-Control-Allow-Origin',origin)
            self.send_header('Access-Control-Allow-Credentials','true')
            self.send_header('Access-Control-Allow-Methods','GET, POST')
            self.send_header('Access-Control-Allow-Headers','X-Lab, Content-Type')
            self.send_header('Vary','Origin')
        for k,v in extra: self.send_header(k,v)
        self.send_header('Content-Length',str(len(data)))
        self.end_headers()
        if data: self.wfile.write(data)
    def do_GET(self):
        path=urlparse(self.path).path
        if path=='/seed':
            self.reply('<h1>Lab cookies installed</h1><a href="http://localhost:18880/">Open lab</a>',html=True,
                extra=[('Set-Cookie',f'{n}=demo; Path=/; HttpOnly; SameSite={s}; Max-Age=600')
                       for n,s in zip(COOKIE_NAMES,('Lax','Strict'))])
        elif path=='/clear':
            self.reply({'cleared':True},extra=[('Set-Cookie',f'{n}=; Path=/; Max-Age=0') for n in COOKIE_NAMES])
        elif path=='/echo': self.reply(self.record())
        elif path=='/audit':
            with LOCK: audit={'changes':CHANGES,'events':list(EVENTS)}
            self.reply(audit)
        else: self.reply(HTML,html=True)
    def do_OPTIONS(self):
        self.record()
        self.reply('',status=204)
    def do_POST(self):
        global CHANGES
        body=self.rfile.read(int(self.headers.get('Content-Length','0')))
        if urlparse(self.path).path=='/report':
            report=json.loads(body)
            (ROOT/'report.json').write_text(json.dumps(report,indent=2),encoding='utf-8')
            self.reply({'saved':True})
        elif urlparse(self.path).path=='/change':
            entry=self.record()
            with LOCK: CHANGES+=1; count=CHANGES
            self.reply({'changes':count,**entry})
        else: self.reply({'error':'not found'},status=404)

if __name__=='__main__':
    servers=[ThreadingHTTPServer(('127.0.0.1',p),Handler) for p in (18880,18881)]
    for server in servers: threading.Thread(target=server.serve_forever,daemon=True).start()
    print('Ready: seed localhost:18881/seed and 127.0.0.1:18881/seed; open localhost:18880',flush=True)
    try: threading.Event().wait()
    except KeyboardInterrupt:
        for server in servers: server.shutdown(); server.server_close()
```

## 저장된 결과 확인

다음은 실행 보고서에서 확인한 핵심 값이다. JSON을 수작업으로 기대값에 맞춘 결과가 아니다.

```text
results: 9 / 9 passed
audit.changes: 2
simple-denied: POST, lax=true, strict=true
preflight-denied: OPTIONS only, lax=false, strict=false
preflight-allowed: OPTIONS -> POST
top-level: GET, lax=true, strict=false, secFetchSite=cross-site
```

## 미검증 경계

| 이번 실행에 없는 조건 | 이어지는 질문 |
| --- | --- |
| HTTPS·Secure·SameSite=None | 실제 배포 origin에서 어떤 쿠키가 저장·전송되는가 |
| 서브도메인·Domain·Path 분기 | 공유 범위와 삭제 범위를 어떻게 제한하는가 |
| OAuth 콜백·리다이렉트·form_post | 콜백 메서드가 시작 요청 쿠키에 어떤 영향을 주는가 |
| 실제 refresh·로그아웃 | 자동 첨부 자격에 서버 CSRF·폐기 정책이 적용되는가 |
| 여러 브라우저·쿠키 차단 설정 | third-party cookie 정책에 따라 무엇이 달라지는가 |
| preflight 캐시 | 정책 변경 후 재검사가 언제 일어나는가 |

이 실험은 로컬 HTTP 브라우저 경계를 확인한다. 프로젝트 로그인 통합이나 운영 도메인의 쿠키 정책을 검증한 것으로 확대하지 않는다.

연결: [쿠키 전송 계약](cookie-transport), [Origin·Site](cors-origin-site), [CSRF 토큰 흐름](csrf-token-flow), [Refresh](token-lifecycle), [개념 그래프](study-map).
