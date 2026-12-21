---
title: "DEXT5 Upload 점검기 — 파일을 읽고 쓰는 경로는 누가 정할까요?"
description: "다운로드할 때는 저장소 밖의 파일이 내려왔고, 업로드할 때는 새 폴더가 생겼어요. 두 현상을 구분하는 기준과 서버에서 경로와 권한을 확인하는 방법을 정리했어요."
categories: [업무, 웹 보안]
tags: [DEXT5Upload, 파일 다운로드, 파일 업로드, 경로 탐색, 접근 제어]
toc: true
date: 2026-12-21 14:50:00 +0900
dx_note: true
---

<div class="dx-note">
<h2 id="finding">1. 첨부파일을 내려받고 올릴 때 발견한 차이</h2>
<p>DEXT5 Upload를 쓰는 웹 서비스에서 첨부파일 저장소 밖의 서버 파일까지 내려받을 수 있었어요. 업로드 요청에서 저장 경로를 바꿨을 때는 새 폴더가 생겼고, 그 안에 파일이 저장됐어요.</p>
<p>두 결과를 나란히 놓고 보니 한 가지 차이가 있었어요. 다운로드에서는 파일이 원래 어디에 있었는지 알 수 있었어요. 업로드에서는 새로 만든 폴더가 어디까지 허용된 공간인지 알 수 없었어요.</p>
<figure class="dx-compare"><figcaption>점검에서 직접 확인한 두 가지 결과</figcaption>
<div class="dx-grid">
<div><b><span aria-hidden="true">↓</span> 다운로드 · 읽기</b><strong>저장소 밖의 파일을 받았어요</strong><small>허용 범위를 벗어난 파일의 내용이 응답에 담겼어요.</small></div>
<div><b><span aria-hidden="true">↑</span> 업로드 · 쓰기</b><strong>새 폴더에 파일이 저장됐어요</strong><small>새 폴더가 허용된 저장소 안에 있는지는 확인하지 못했어요.</small></div>
</div></figure>
<h2 id="details">2. 파일 경로가 바뀌면 어떤 문제가 생길까요?</h2>
<h3>다운로드에서 판단 근거가 된 건 응답에 담긴 파일이었어요</h3>
<p>DEXT5Handler의 응답과 업로드 설정을 살펴보다가 다운로드 요청에 파일 경로가 들어 있는 걸 발견했어요. 경로가 보인다는 사실만으로는 사용자가 그 파일을 받을 수 있는지 알기 어려워요.</p>
<p>이번에는 첨부파일 저장소 밖에 있는 파일의 내용까지 응답으로 돌아왔어요. 서비스가 파일을 읽는 과정에서 허용된 폴더의 경계를 지키지 못한 거예요. 이런 문제를 <strong>경로 탐색(Path Traversal)</strong>이라고 해요.</p>
<figure class="dx-check"><figcaption>서버가 읽을 수 있는 파일과 사용자가 받을 수 있는 파일</figcaption>
<div class="zone"><b>서비스 계정이 읽을 수 있는 영역</b>
<div class="dx-grid"><div><b>첨부파일 저장소 안</b><strong>게시글에 등록된 파일</strong><small>글과 첨부파일을 볼 권한이 있으면 제공해요.</small></div><div class="outside"><b>첨부파일 저장소 밖</b><strong>서비스 설정 파일 등</strong><small>서비스 운영에 쓰더라도 다운로드는 거부해야 해요.</small></div></div></div>
<div class="legend">권한 범위를 설명하기 위한 예시예요. 실제 점검한 서버의 폴더 구조나 파일명은 생략했어요.</div></figure>
<p>파일 위치를 암호화해서 전달하더라도 이 경계는 그대로 필요해요. 요청에 경로가 어떤 형태로 담겼든 서버가 마지막에 여는 파일은 사용자가 받아도 되는 파일이어야 하니까요.</p>
<h3>업로드에서는 새 폴더가 생긴 위치가 중요했어요</h3>
<p>업로드 요청에 담긴 저장 경로 값을 바꾸자 서버가 기존에 없던 폴더를 만들었어요. 업로드한 파일도 원래 지정된 위치 대신 새 폴더에 저장됐어요.</p>
<p>개인 자료실에서 내 폴더 아래에 ‘회의록’ 폴더를 만드는 상황을 생각해 볼게요. 사용자가 하위 폴더를 만들 수 있는 서비스라면 자연스러운 동작이에요. 그런데 같은 저장소 안이라도 다른 팀의 자료실에 쓸 권한이 없다면 판단이 달라져요.</p>
<figure class="dx-check"><figcaption>새 폴더가 생긴 위치에 따라 달라지는 판단</figcaption><table><thead><tr><th scope="col">저장 위치</th><th scope="col">폴더 생성 권한</th><th scope="col">판단</th></tr></thead><tbody><tr><th scope="row">내 자료실 안</th><td data-label="폴더 생성 권한">하위 폴더 생성을 허용해요.</td><td data-label="판단">서비스 정책에 맞는 동작이에요.</td></tr><tr><th scope="row">다른 팀 자료실</th><td data-label="폴더 생성 권한">같은 저장소지만 쓰기 권한이 없어요.</td><td data-label="판단">사용자별 권한 검사가 제대로 작동하지 않았어요.</td></tr><tr><th scope="row">저장소 밖</th><td data-label="폴더 생성 권한">서비스가 이 위치에 저장하는 걸 금지해요.</td><td data-label="판단">허용된 경로를 벗어난 쓰기 문제예요.</td></tr></tbody></table></figure>
<p>당시 새 폴더의 실제 위치와 사용자별 폴더 생성 정책은 확인하지 못했어요. 그래서 <strong>저장 위치를 바꿀 수 있었다는 사실</strong>까지 기록하고, 저장소 밖에 파일을 쓸 수 있었는지는 판단을 보류했어요.</p>
<h3>한쪽을 고치면 다른 쪽도 해결될까요?</h3>
<p>두 기능 모두 파일의 실제 위치와 사용자 권한을 확인해야 해요. 다만 같은 파일을 다루더라도 필요한 권한은 달라요. 공지사항 첨부파일은 직원 누구나 받을 수 있어도 새 파일을 올릴 수 있는 사람은 담당자뿐일 수 있거든요.</p>
<figure class="dx-check"><figcaption>읽기와 쓰기에서 공통으로 확인할 조건</figcaption>
<div class="route"><strong>실제 경로가 허용된 저장소 안에 있나요?</strong><small>범위를 벗어나거나 위치를 확인할 수 없으면 중단</small></div>
<div class="fork" aria-hidden="true"></div>
<div class="dx-grid"><div><b>다운로드</b><strong>이 파일을 읽을 권한이 있나요?</strong><small>권한이 있을 때만 파일 내용 전송</small></div><div><b>업로드</b><strong>이 폴더에 쓸 권한이 있나요?</strong><small>권한이 있을 때만 폴더 생성 및 저장</small></div></div>
<div class="legend">서버가 확인해야 할 조건을 그린 그림이에요. 제품 내부 구현은 확인하지 못했어요.</div></figure>
<p>경로를 검사하는 코드를 두 기능이 공유한다면 같은 오류가 읽기와 쓰기에 모두 영향을 줄 수 있어요. 반대로 업로드 쪽에서만 폴더 생성 권한을 빠뜨렸다면 다운로드 코드를 수정해도 그 문제는 남아요.</p>
<p>이번 점검에서 두 기능의 공통점은 요청에 담긴 경로가 실제 파일 처리에 영향을 줬다는 점이에요. 같은 코드에서 문제가 생겼는지, 새로 올린 파일을 다운로드 기능으로 다시 읽을 수 있었는지는 확인하지 못했어요.</p>
<h2 id="advisories">3. 관련 CVE와 유사 사례</h2>
<p>이번에 발견한 다운로드 취약점과 가장 비슷한 사례는 <strong>CVE-2020-35362</strong>예요. 두 사례 모두 첨부파일로 허용한 범위 밖의 파일을 내려받을 수 있었어요.</p>
<figure class="dx-check"><figcaption>공개 기록과 이번 점검의 접점</figcaption><table><thead><tr><th scope="col">공개 기록</th><th scope="col">자료에서 확인한 내용</th><th scope="col">이번 사례와의 관계</th></tr></thead><tbody><tr><th scope="row">CVE-2020-35362</th><td data-label="자료에서 확인한 내용">DEXT5Upload 2.7.1262310 이하의 다운로드 경로 탐색 문제예요.</td><td data-label="이번 사례와의 관계">다운로드 결과가 비슷해요. 업로드 동작까지 설명하지는 않아요.</td></tr><tr><th scope="row">KVE-2025-0677</th><td data-label="자료에서 확인한 내용">라온위즈가 2025년 9월 22일 공개한 DEXT5 Upload 보안 패치예요.</td><td data-label="이번 사례와의 관계">운영 중인 서버 모듈에 어떤 패치를 적용했는지 대조할 자료예요.</td></tr></tbody></table></figure>
<p>점검 당시 서버 모듈의 버전과 패치 이력을 확인하지 못했어요. 그래서 이번 현상에 특정 취약점 번호를 붙이지 않았어요.</p>
<p>약점 유형을 분류할 때는 CWE를 참고할 수 있어요. 외부 입력이 파일 경로를 결정하는 문제는 CWE-73과 관련이 있어요. 그 결과 허용된 폴더를 벗어났다면 경로 탐색(CWE-22)으로 더 구체적으로 설명할 수 있어요.</p>
<h2 id="remediation">4. 조치 방법과 조치 후 확인할 점</h2>
<h3>서버가 파일 위치를 결정하도록 해요</h3>
<p>우선 저장소 밖의 파일을 제공하는 동작을 차단하고, 문제가 있는 기능은 수정할 때까지 제한해요. 운영 중인 서버 모듈의 버전을 제조사 패치 내역과 대조해요. 서비스에서 직접 작성한 파일 처리 코드도 함께 검토해요.</p>
<p>다운로드할 때는 사용자가 보낸 파일 식별자로 서버가 등록된 파일 위치를 찾아요. 이때 식별자를 안다는 이유만으로 파일을 제공하면 비공개 글의 첨부파일도 노출될 수 있어요. 요청할 때마다 해당 글과 파일을 볼 권한을 확인해야 해요.</p>
<p>업로드할 때는 서버가 사용자와 업무별로 저장할 위치를 정해요. 폴더를 만드는 작업도 권한을 확인한 뒤에 시작해요. 순서가 바뀌면 파일 저장은 거부해도 빈 폴더가 남을 수 있어요.</p>
<h3>정상 요청과 거부한 요청을 함께 확인해요</h3>
<figure class="dx-check"><figcaption>조치 후 기대하는 결과</figcaption><table><thead><tr><th scope="col">기능</th><th scope="col">권한이 있을 때</th><th scope="col">권한이 없을 때</th></tr></thead><tbody><tr><th scope="row">다운로드</th><td data-label="권한이 있을 때">요청한 첨부파일만 받아요.</td><td data-label="권한이 없을 때">응답에 파일 내용이 포함되지 않아요.</td></tr><tr><th scope="row">업로드</th><td data-label="권한이 있을 때">지정된 위치에만 파일이 저장돼요.</td><td data-label="권한이 없을 때">새 파일도 빈 폴더도 생기지 않아요.</td></tr></tbody></table></figure>
<p>다운로드는 응답에 파일이 담겼는지 확인할 수 있어요. 업로드는 화면에 실패 메시지가 떴어도 서버에 무엇이 남았는지 알기 어려워요. 이 부분은 운영 담당자가 저장소에서 실제 생성 여부를 확인해야 해요.</p>
<p>마지막으로 업로드 파일은 웹 서비스의 코드 실행 영역과 분리해요. 서비스 계정에도 업무에 필요한 폴더에만 읽기와 쓰기 권한을 부여해요.</p>
<div class="dx-refs"><strong>참고 자료</strong><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-35362">NVD · CVE-2020-35362</a><a href="https://www.dext5.com/page/support/notice_view.aspx?pSeq=53">라온위즈 · DEXT5 Upload 보안 패치</a><a href="https://cwe.mitre.org/data/definitions/22.html">MITRE · CWE-22 경로 탐색</a><a href="https://cwe.mitre.org/data/definitions/73.html">MITRE · CWE-73 외부 입력에 의한 파일 경로 제어</a><a href="https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html">OWASP · 파일 업로드 보안 가이드</a><a href="https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html">OWASP · 접근 권한 관리 가이드</a></div>
</div><aside class="ai-notice" style="margin-top:2.5rem;padding-top:1.2rem;border-top:1px solid rgba(128,145,160,.35);font-size:.93rem;line-height:1.8"><strong>이 블로그의 AI 활용 안내</strong><br>글의 초안 작성과 문장 편집, 도표 제작에 ChatGPT를 활용해요. 글쓴이가 내용을 검토하고 공개할 버전을 결정해요.</aside>
