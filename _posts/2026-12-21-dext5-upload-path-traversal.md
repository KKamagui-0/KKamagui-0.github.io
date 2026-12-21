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
<h2 id="finding">파일을 내려받고 올릴 때 어떤 일이 있었나요?</h2>
<p>DEXT5 Upload를 쓰는 웹 서비스에서 첨부파일 저장소 밖의 서버 파일까지 내려받을 수 있었어요. 업로드 요청에서 저장 경로를 바꾸자 새 폴더가 생기고 그 안에 파일이 저장됐어요.</p>
<p>두 경우 모두 요청에 담긴 경로가 파일 위치에 영향을 줬어요. 그런데 <strong>저장소 밖까지 접근한 사실을 확인한 건 다운로드 쪽이에요.</strong></p>
<figure class="dx-compare"><figcaption>같은 경로 변경, 서로 다른 결과</figcaption>
<div class="dx-grid">
<div><b><span aria-hidden="true">↓</span> 다운로드 · 읽기</b><strong>저장소 밖의 파일을 받았어요</strong><small>허용 범위를 벗어난 파일의 내용이 응답에 담겼어요.</small></div>
<div><b><span aria-hidden="true">↑</span> 업로드 · 쓰기</b><strong>새 폴더에 파일이 저장됐어요</strong><small>새 폴더가 허용된 저장소 안에 있는지는 확인하지 못했어요.</small></div>
</div></figure>
<h2 id="details">두 현상은 어떻게 연결될까요?</h2>
<p>다운로드 요청에서 처음 눈에 띈 건 파일 경로였어요. 경로가 보인다는 사실만으로는 그 파일을 받을 수 있는지 알 수 없어요. 이번에는 서버가 첨부파일로 제공할 이유가 없는 내부 파일까지 보내 줬어요. 이렇게 허용된 폴더를 벗어나 파일에 접근하는 문제를 <strong>경로 탐색(Path Traversal)</strong>이라고 해요.</p>
<p>업로드에서는 새 폴더를 만들 권한이 누구에게 있는지가 중요해요. 예를 들어 개인 자료실에서 내 폴더 아래에 새 폴더를 만드는 건 정상일 수 있어요. 같은 기능으로 쓰기 권한이 없는 다른 팀의 자료실에 파일을 저장할 수 있다면 문제가 돼요.</p>
<p>두 기능이 경로를 검사하는 코드를 함께 쓴다면 하나의 오류가 읽기와 쓰기에 모두 영향을 줄 수 있어요. 다만 이번 점검에서는 두 기능이 같은 코드를 쓰는지, 새로 올린 파일을 다운로드 기능으로 다시 읽을 수 있는지는 확인하지 못했어요.</p>
<h2 id="advisories">관련 CVE와 유사 사례</h2>
<p>이번에 발견한 다운로드 취약점과 가장 비슷한 사례는 <strong>CVE-2020-35362</strong>예요. DEXT5 Upload 2.7.1262310 이하에서 허용된 폴더 밖의 파일을 내려받을 수 있었어요.</p>
<p>라온위즈는 2025년 9월에도 DEXT5 Upload 보안 패치(KVE-2025-0677)를 공개했어요. 당시 점검한 서버의 버전과 패치 이력은 알 수 없어 어느 사례에 해당하는지는 단정하기 어려워요.</p>
<p>업로드 쪽은 외부 입력이 파일 경로를 결정하는 문제(CWE-73)와 관련이 있어요. 실제 저장 위치가 허용된 폴더 밖이라면 경로 탐색(CWE-22)에도 해당할 수 있어요.</p>
<h2 id="remediation">파일을 읽고 쓰는 범위는 어떻게 제한할까요?</h2>
<p>먼저 저장소 밖의 파일을 제공하는 동작을 차단해요. 운영 중인 서버 모듈의 버전을 제조사 패치 내역과 대조하고, 서비스에서 직접 작성한 파일 처리 코드도 함께 확인해요.</p>
<p>서버가 파일 식별자로 저장 위치를 찾고, 파일을 열거나 만들기 직전에 실제 경로와 사용자 권한을 확인하도록 해요. 위치를 확인할 수 없으면 처리를 중단해요.</p>
<figure class="dx-check"><figcaption>기능별 조치와 확인 기준</figcaption>
<table><thead><tr><th scope="col">기능</th><th scope="col">서버에서 확인할 권한</th><th scope="col">요청을 거부했을 때</th></tr></thead>
<tbody><tr><th scope="row">다운로드</th><td>해당 첨부파일을 읽을 수 있는지</td><td>응답에 파일 내용이 없어야 해요.</td></tr>
<tr><th scope="row">업로드</th><td>해당 위치에 폴더와 파일을 만들 수 있는지</td><td>파일도 빈 폴더도 남지 않아야 해요.</td></tr></tbody></table></figure>
<p>업로드 파일은 웹 서비스가 코드를 실행하는 위치와 분리해요. 서비스 계정에도 업무에 필요한 폴더에만 읽기와 쓰기 권한을 부여해요.</p>
<div class="dx-refs"><strong>참고 자료</strong><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-35362">NVD · CVE-2020-35362</a><a href="https://www.dext5.com/page/support/notice_view.aspx?pSeq=53">라온위즈 · DEXT5 Upload 보안 패치</a><a href="https://cwe.mitre.org/data/definitions/22.html">MITRE · CWE-22 경로 탐색</a><a href="https://cwe.mitre.org/data/definitions/73.html">MITRE · CWE-73 외부 입력에 의한 파일 경로 제어</a><a href="https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html">OWASP · 파일 업로드 보안 가이드</a></div>
</div><aside class="ai-notice" style="margin-top:2.5rem;padding-top:1.2rem;border-top:1px solid rgba(128,145,160,.35);font-size:.93rem;line-height:1.8"><strong>이 블로그의 AI 활용 안내</strong><br>글의 초안 작성과 문장 편집, 도표 제작에 ChatGPT를 활용해요. 글쓴이가 내용을 검토하고 공개할 버전을 결정해요.</aside>
