---
title: "DEXT5 Upload 사용 사례 — 첨부파일 저장소 밖의 파일이 내려온 이유"
description: "첨부파일 다운로드에서 확인한 경로 탐색 문제를 유사 사례와 비교하고, 서버에서 파일 위치와 읽기 권한을 관리하는 방법을 정리했어요."
categories: [업무, 웹 보안]
tags: [DEXT5Upload, 파일 다운로드, 경로 탐색, 접근 제어]
toc: true
date: 2026-12-21 14:50:00 +0900
dx_note: true
---

<div class="dx-note">
<h2 id="finding">발견된 취약점</h2>
<p>DEXT5 Upload를 쓰는 웹 서비스를 점검하다가 첨부파일 다운로드 기능으로 <strong>서버 내부 파일까지 내려받을 수 있다는 사실</strong>을 확인했어요. 서버가 다운로드 범위를 첨부파일 저장소 안으로 제한하지 못한 거예요.</p>
<p>이처럼 외부 입력에 따라 허용된 폴더 밖의 파일에 접근할 수 있는 문제를 <a href="https://cwe.mitre.org/data/definitions/22.html">경로 탐색(Path Traversal, CWE-22)</a>이라고 해요.</p>
<h2 id="details">취약점의 상세 내용과 발생 원인</h2>
<p>DEXT5Handler의 응답과 업로드 설정을 살펴보던 중, 다운로드 요청에 담긴 문자열이 눈에 띄었어요. Burp Suite로 내용을 읽어 보니 그 안에 파일 경로가 들어 있었어요.</p>
<p>경로가 보인다는 사실만으로는 서버가 어디까지 접근을 허용하는지 알기 어려워요. 이번에는 요청에 담긴 경로가 달라지자 <strong>그 위치에 있는 내부 파일의 내용까지 응답으로 돌아왔어요.</strong></p>
<figure class="dx-flow">
<figcaption>다운로드 대상이 첨부파일 저장소 밖에 있다면?</figcaption>
<div class="dx-source">저장소 밖의 서버 내부 파일</div>
<div class="dx-branches">
<div><b>정상 동작</b><span>허용 범위 밖이므로 거부</span><em>파일 내용 전송 안 함</em></div>
<div><b>이번에 확인한 동작</b><span>저장소 밖의 파일도 허용</span><em>내부 파일 내용 전송</em></div>
</div>
</figure>
<p>서버가 읽을 수 있는 파일과 사용자가 내려받아도 되는 파일은 달라요. 예를 들어 서비스 운영에 필요한 설정 파일도 첨부파일로 제공할 이유는 없어요.</p>
<p>이 서비스에서는 <strong>두 범위를 구분하는 경로 제한이 제대로 작동하지 않았어요.</strong> 제품 내부와 서비스 연동 코드 중 어디에서 경로 검증이 실패했는지는 확인하지 못했어요.</p>
<p>당시 기록만으로는 문자열을 디코딩했는지 복호화했는지도 구분하기 어려워요. 다만 경로를 암호화하더라도 서버는 파일을 열기 전에 실제 위치를 확인해야 해요.</p>
<h2 id="advisories">관련 CVE와 유사 사례</h2>
<p>이번에 발견한 취약점과 가장 비슷한 사례는 <strong>CVE-2020-35362</strong>예요. 다운로드 과정에서 허용된 폴더 밖의 파일까지 받을 수 있었다는 점이 같아요.</p>
<p>같은 제품의 다운로드 기능과 관련해 라온위즈가 2025년에 공개한 <strong>KVE-2025-0677</strong>도 함께 비교해 봤어요.</p>
<figure class="dx-summary"><figcaption>DEXT5 Upload 다운로드 취약점 비교</figcaption><dl>
<dt><a href="https://nvd.nist.gov/vuln/detail/CVE-2020-35362">CVE-2020-35362</a></dt><dd>다운로드를 처리하는 JSP에서 발생한 경로 탐색 문제<small>영향 버전 · DEXT5Upload 2.7.1262310 이하</small></dd>
<dt><a href="https://www.dext5.com/page/support/notice_view.aspx?pSeq=53">KVE-2025-0677</a></dt><dd>요청값을 바꿔 외부 파일 다운로드로 위장할 수 있었던 문제<small>수정 버전 · Java 및 .NET 서버 모듈 2.7.1755635.1430.02 이상</small></dd>
</dl></figure>
<p>점검 당시 서버 모듈의 버전과 패치 이력은 확인하지 못했어요. 따라서 이번 사례가 위 취약점 중 하나에 해당하는지는 확실하지 않아요.</p>
<h2 id="remediation">조치 방법</h2>
<p>먼저 문제가 있는 다운로드 기능을 일시적으로 제한해요. 운영 중인 서버 모듈의 버전과 패치 이력을 제조사 공지와 대조해 필요한 업데이트를 적용해요.</p>
<p>서비스에서 첨부파일을 처리할 때는 다음 세 가지를 확인해요.</p>
<ol class="dx-actions">
<li><strong>저장 위치는 서버에서 결정해요.</strong> 사용자가 첨부파일 식별자를 보내면 서버는 미리 등록해 둔 경로를 찾아요.</li>
<li><strong>파일을 열기 전에 최종 경로를 확인해요.</strong> 실제 위치가 저장소 밖이거나 위치를 확인할 수 없으면 전송을 거부해요.</li>
<li><strong>요청마다 <a href="https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html">사용자의 읽기 권한</a>을 확인해요.</strong> 같은 폴더에 저장된 파일이라도 공개 글과 비공개 글의 첨부파일은 읽을 수 있는 사람이 다르니까요.</li>
</ol>
<p>조치 후에는 정상 첨부파일을 권한이 있는 사용자만 받을 수 있어야 해요. 저장소 밖의 파일은 게시글을 읽을 권한이 있어도 다운로드할 수 없어야 해요.</p>

</div><aside class="ai-notice" style="margin-top:2.5rem;padding-top:1.2rem;border-top:1px solid rgba(128,145,160,.35);font-size:.93rem;line-height:1.8"><strong>이 블로그의 AI 활용 안내</strong><br>글의 초안 작성과 문장 편집, 도표 제작에 ChatGPT를 활용해요. 글쓴이가 내용을 검토하고 공개할 버전을 결정해요.</aside>
