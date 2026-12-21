---
title: "PHP SQL 인젝션, prepare()를 써도 왜 문제가 됐을까요?"
description: "PHP mysqlnd의 SQL 인젝션 취약점(CVE-2026-151070)이 발생하는 조건과 PHP 계열별 수정 버전, 예방과 침해 의심 시 대응 방법을 정리했어요."
categories: [공부, 웹 보안]
tags: [PHP, MySQL, SQL Injection, CVE-2026-151070]
toc: true
date: 2026-12-21 00:01:00 +0900
php_note: true
---

<div class="phpnote">
<p>SQL 인젝션은 데이터베이스가 사용자 입력을 SQL 명령으로 잘못 읽는 문제예요. 공격자가 권한 밖의 데이터를 읽거나 바꿀 수 있어요.</p>
<p>이번 PHP 취약점은 <code>prepare()</code>를 써도 생길 수 있어요. PHP가 검색어를 SQL에 합쳐 보내는 과정에서 따옴표를 잘못 처리하기 때문이에요. <strong>MySQL 서버가 직접 준비한 쿼리는 이번 취약점의 영향을 받지 않아요.</strong></p>
<aside><b>CVE-2026-151070 · 영향을 받으려면 세 조건이 모두 맞아야 해요</b>
<ul><li>PHP의 MySQL 드라이버인 <code>mysqlnd</code>에 패치를 적용하지 않았어요.</li>
<li>PHP와 MySQL 사이의 <strong>연결 문자셋</strong>이 <code>gb18030</code>이에요.</li>
<li>PDO 에뮬레이션이나 이스케이프 함수로 외부 입력을 SQL에 넣어요.</li></ul></aside>
<p>여기서 헷갈리기 쉬운 게 문자셋이에요. 테이블에 <code>utf8mb4</code>로 저장해도 연결에는 다른 문자셋을 쓸 수 있어요. <strong>연결 자체가 <code>utf8mb4</code>라면 이번 취약점의 영향은 없어요.</strong></p>
<h2 id="search">검색어는 언제 SQL에 들어갈까요?</h2>
<p>블로그에서 글 제목을 검색할 때를 예로 들어 볼게요. PHP 코드에 똑같이 <code>prepare()</code>가 있어도 MySQL이 받는 내용은 달라요.</p>
<figure><div class="phgrid">
<section><b>PDO 에뮬레이션</b><div class="phbox"><small>PHP가 검색어를 넣어 전송</small>검색어가 들어간 SQL</div><i aria-hidden="true">↓</i><div class="phwire"><span>MySQL이 문장 전체를 해석</span></div></section>
<section><b>MySQL 서버 측 준비문</b><div class="phbox"><small>PHP가 두 단계로 전송</small>① SQL 틀　② 검색어</div><i aria-hidden="true">↓</i><div class="phwire"><span>MySQL이 검색어를 값으로만 처리</span></div></section></div>
<figcaption>서버 측 준비문에서는 검색어가 도착하기 전에 SQL 구조가 정해져요.</figcaption></figure>
<h2 id="escaping">따옴표가 왜 문제가 됐을까요?</h2>
<p>PHP는 검색어 속 따옴표를 일반 문자로 표시하려고 앞에 역슬래시를 붙여요. 이 처리를 이스케이프라고 해요.</p>
<p><code>gb18030</code>에서는 여러 바이트가 한 글자를 이룰 수 있어요. 특정 입력을 받으면 MySQL이 역슬래시까지 앞 글자의 일부로 읽어요.</p>
<figure class="phbytes"><div><b>PHP가 의도한 구분</b><div class="phrow"><span>앞선 바이트</span><span>역슬래시 ＋ 따옴표</span></div></div>
<div><b>MySQL이 읽은 구분</b><div class="phrow"><span>앞선 바이트 ＋ 역슬래시</span><span>따옴표</span></div></div>
<figcaption>역슬래시가 앞쪽에 묶이면 따옴표가 문자열의 끝을 표시하게 돼요.</figcaption></figure>
<h2 id="prevention">개발 단계에서 어떻게 막을까요?</h2>
<p>검색어를 SQL에 직접 붙이지 않고, MySQL이 준비한 문장에 값으로 전달해요. PDO를 쓴다면 에뮬레이션을 끄고 실제로 서버 측 준비문을 쓰는지도 확인해요.</p>
<p>검색 전용 DB 계정에는 검색에 필요한 데이터의 조회 권한만 주세요. 이 설정은 입력 처리 오류가 생겨도 해당 계정으로 글을 수정하거나 삭제하지 못하게 해요.</p>
<h2 id="patch">취약한 버전을 발견했다면 무엇부터 할까요?</h2>
<p>운영팀은 서비스가 실제로 쓰는 PHP 패키지와 DB 연결 문자셋을 확인해요. 웹 응답만으로는 두 설정이나 패치 여부를 확정하기 어려워요.</p>
<p>아래는 PHP 개발팀이 배포한 최초 수정 버전이에요. 해당 계열에서 이 버전 이상으로 업데이트하세요. 배포판이 보안 수정만 따로 반영했다면 패키지 보안 공지를 기준으로 판단해요.</p>
<table><thead><tr><th>PHP 계열</th><th>영향 버전</th><th>최초 수정 버전</th></tr></thead><tbody><tr><th scope="row">8.2.x</th><td>8.2.37 미만</td><td><strong>8.2.37</strong></td></tr><tr><th scope="row">8.3.x</th><td>8.3.38 미만</td><td><strong>8.3.38</strong></td></tr><tr><th scope="row">8.4.x</th><td>8.4.29 미만</td><td><strong>8.4.29</strong></td></tr><tr><th scope="row">8.5.x</th><td>8.5.14 미만</td><td><strong>8.5.14</strong></td></tr><tr><th scope="row">8.6.x</th><td>8.6.1 미만</td><td><strong>8.6.1</strong></td></tr></tbody></table>
<p><strong>바로 패치하기 어렵다면</strong> 문제가 되는 검색 기능을 일시 제한해요. PDO 에뮬레이션을 꺼도 <code>PDO::quote()</code>나 <code>mysqli_real_escape_string()</code>을 직접 쓰는 코드는 그대로 남아요.</p>
<p>패치 후에는 모든 웹 서버가 수정된 패키지로 실행 중인지 확인해요. 검색어에 한글이나 작은따옴표가 들어가도 기대한 글만 나오는지 확인하세요. 이 기능 테스트만으로 패치 적용을 증명할 수는 없어요.</p>
<h2 id="response">이미 데이터에 접근한 흔적이 있다면요?</h2>
<p>싱가포르 사이버보안청은 2026년 12월 18일 실제 악용 보고를 언급했어요. 우리 서비스에서 취약한 버전을 썼다는 사실만으로 침해를 단정할 수는 없어요.</p>
<ol class="response"><li><strong>기록 보존과 확산 차단</strong> 의심 시각과 함께 웹·앱 로그, DB 감사 기록을 보존해요. 접근이 계속된다면 해당 기능이나 계정의 접근을 즉시 제한해요.</li>
<li><strong>피해 범위 확인</strong> 요청 시각과 DB 작업 기록을 대조해요. 어떤 계정이 어느 데이터를 읽거나 바꿨는지 구분해요. 기록이 부족한 구간은 확인 불가로 남겨요.</li>
<li><strong>복구와 재발 방지</strong> 패치 후 변경된 데이터는 신뢰할 수 있는 백업과 비교해 복구해요. 노출된 인증정보는 교체하고, 서비스 재개 후 같은 이상 징후가 반복되는지 확인해요.</li></ol>
<p>패치를 적용해도 과거에 누가 어떤 정보를 읽었는지는 알 수 없어요. 그래서 조치 기록에는 <strong>패치 적용 여부와 피해 조사 결과</strong>를 따로 남겨요.</p>
<section class="php-references" aria-label="참고 자료"><b>참고 자료</b>
<a href="https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph">PHP 개발팀 · mysqlnd 취약점과 영향 범위</a>
<a href="https://www.krcert.or.kr/kr/bbs/view.do?bbsId=B0000133&amp;menuNo=205020&amp;nttId=73334">KISA · PHP 제품 보안 업데이트 권고</a>
<a href="https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-185/">싱가포르 사이버보안청 · 악용 보고</a>
<a href="https://security-tracker.debian.org/tracker/CVE-2026-151070">Debian · 패키지별 수정 현황</a><a href="https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html">OWASP · SQL 인젝션 예방</a>
<a href="https://csrc.nist.gov/pubs/sp/800/61/r3/final">NIST SP 800-61 Rev. 3 · 침해사고 대응</a></section></div><aside class="ai-notice" style="margin-top:2.5rem;padding-top:1.2rem;border-top:1px solid rgba(128,145,160,.35);font-size:.93rem;line-height:1.8"><strong>이 블로그의 AI 활용 안내</strong><br>글의 초안 작성과 문장 편집, 도표 제작에 ChatGPT를 활용해요. 글쓴이가 내용을 검토하고 공개할 버전을 결정해요.</aside>
