---
title: "동형암호와 CKKS, 암호를 풀지 않고 계산하는 법"
description: "EBS 〈취미는 과학〉을 보고 동형암호의 원리와 CKKS의 근사 연산을 정리했어요. 보안 점검에서 복호화 권한과 계산 결과를 어떻게 구분할지도 다뤘습니다."
categories: [공부, 암호학]
tags: [동형암호, CKKS, AI 보안, 취미는 과학]
toc: true
date: 2026-12-20 00:25:00 +0900
he_note: true
---

<div class="he-note"><p>동형암호를 쓰면 서버가 원래 숫자를 읽지 않고도 계산할 수 있어요. 계산이 끝나도 서버에는 암호문만 남아요. 답은 비밀키를 가진 쪽에서 확인합니다.</p>
<p>제가 동형암호를 공부한 계기는 EBS <a href="https://www.youtube.com/watch?v=8wuBCBbOeGQ">〈취미는 과학〉 암호 편</a>이었어요. 방송에 나온 천정희 교수의 CKKS 논문을 찾아보다가 제목에서 한 단어가 눈에 걸렸습니다.</p>
<p><strong>Approximate. 근삿값이라는 뜻이에요.</strong></p>
<p>암호를 풀었는데 끝자리가 조금 달라져도 괜찮을까요? 이유를 이해하려고 정수 덧셈부터 소수 곱셈까지 직접 적어 봤어요.</p>
<h2 id="서버는-3과-5를-모르고-어떻게-더할까요">서버는 3과 5를 모르고 어떻게 더할까요?</h2>
<p>웹 점검을 하다 보면 HTTPS 요청에서도 입력값이 보일 때가 있어요. 브라우저나 서버처럼 TLS 연결이 끝나는 지점에서는 자연스러운 일이에요. 전송 중에 보호하던 내용을 그 지점에서 다시 읽을 수 있으니까요.</p>
<p>그런데 계산을 맡긴 서버에도 입력값을 보여 주고 싶지 않다면요? 사용자가 3과 5를 각각 암호화한 다음 서버에 보내는 상황을 가정해 볼게요.</p>
<p><img src="/assets/img/he/flow.svg" alt="사용자가 3과 5를 암호화하면 외부 서버는 암호문 두 개를 더하고, 사용자가 결과를 복호화해 8을 확인합니다."></p>
<p>서버는 암호문 A와 B를 받아 해당 암호 방식의 덧셈 연산을 수행해요. 그 결과인 C도 암호문입니다. 사용자가 C를 복호화하면 8이 나와요.</p>
<pre class="text"><code>A = Enc(pk, 3)
B = Enc(pk, 5)
C = Eval(Add, A, B)

Dec(sk, C) = 8</code></pre>
<p>여기서 눈여겨볼 부분은 <strong>서버가 실행하는 Eval에 비밀키가 없다는 점</strong>이에요. 사용자는 공개키 <code>pk</code>로 입력을 암호화하고, 비밀키 <code>sk</code>로 결과를 읽어요.</p>
<p>이 예시는 8을 정확히 표현할 수 있는 정수 연산을 가정했어요. 원래 숫자를 더한 값과 암호문을 더한 뒤 복호화한 값이 같죠. 이렇게 덧셈의 관계가 유지되는 성질을 동형성이라고 해요.</p>
<h2 id="ckks가-근삿값을-쓰는-이유">CKKS가 근삿값을 쓰는 이유</h2>
<p>AI 모델은 소수점이 붙은 가중치를 곱하고 더하는 일이 많아요. CKKS는 이런 계산을 암호문 상태에서 처리하면서 필요한 정밀도를 조절할 수 있는 방식이에요.</p>
<p>소수 두 개를 곱해 보면 정밀도 이야기가 왜 나오는지 감이 옵니다. 먼저 1.25와 0.40을 각각 100배 해서 정수로 적어 볼게요.</p>
<p><img src="/assets/img/he/scale.svg" alt="125와 40을 곱하면 5,000입니다. 배율을 10,000배에서 100배로 줄이면 50이 되고, 값은 여전히 0.5입니다."></p>
<p>두 수에 각각 100을 곱했으니 곱셈 결과의 배율은 10,000이에요. 5,000을 100으로 나누고 배율도 100으로 줄이면 50이 남습니다. 50을 배율 100으로 읽으면 원래 답인 0.5가 나와요.</p>
<p>이번에는 <strong>1.23 × 0.45</strong>로 숫자만 조금 바꿔 볼게요.</p>
<div class="sheet compare" style="--accent:#8dedcf"><div class="cap" id="tab0">배율과 반올림</div><table aria-label="배율과 반올림">
<thead>
<tr class="header">
<th scope="col">계산 단계</th>
<th scope="col">식</th>
<th scope="col">결과</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td data-label="계산 단계">원래 두 수의 곱</td>
<td data-label="식">1.23 × 0.45</td>
<td data-label="결과">0.5535</td>
</tr>
<tr class="even">
<td data-label="계산 단계">각 수를 100배 한 뒤 곱하기</td>
<td data-label="식">123 × 45</td>
<td data-label="결과">5,535</td>
</tr>
<tr class="odd">
<td data-label="계산 단계">배율을 줄이고 정수로 반올림</td>
<td data-label="식">5,535 ÷ 100</td>
<td data-label="결과">55.35 → 55</td>
</tr>
<tr class="even">
<td data-label="계산 단계">배율 100으로 읽기</td>
<td data-label="식">55 ÷ 100</td>
<td data-label="결과">0.55</td>
</tr>
</tbody>
</table>
</div><p>처음에는 딱 나누어떨어졌지만 이번에는 반올림하면서 0.0035만큼 차이가 났어요. 이 숫자는 원리를 설명하려고 소수점 두 자리만 남긴 예시에서 나온 값입니다. 실제 CKKS의 오차는 설정과 계산 과정에 따라 달라져요.</p>
<p>CKKS에서는 배율을 <strong>스케일</strong>, 곱셈 뒤 커진 스케일을 줄이는 연산을 <strong>리스케일링</strong>이라고 해요. 실제로는 암호문 계수에 나눗셈과 반올림을 적용하면서 모듈러스도 줄입니다. 위 계산은 그중 배율과 반올림의 관계만 떼어 낸 거예요.</p>
<h3 id="ai-모델에서는-어느-정도의-오차까지-괜찮을까요">AI 모델에서는 어느 정도의 오차까지 괜찮을까요?</h3>
<p>예측 점수가 0.8 이상이면 담당자가 한 번 더 검토한다고 가정해 볼게요. 원래 모델의 점수는 0.7999였는데 암호화 연산을 거친 뒤 0.8001이 나왔어요.</p>
<p>차이는 0.0002예요. 그런데 담당자의 검토 목록에는 두 번째 결과만 올라갑니다. 이런 서비스라면 저는 평균 오차 옆에 <strong>판정이 달라진 건수</strong>도 함께 적겠어요.</p>
<div class="sheet compare" style="--accent:#a8cbff"><div class="cap" id="tab1">정수 연산과 근사 연산</div><table aria-label="정수 연산과 근사 연산">
<thead>
<tr class="header">
<th scope="col">방식</th>
<th scope="col">연산의 특징</th>
<th scope="col">결과를 검토할 때</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td data-label="방식">BFV · BGV</td>
<td data-label="연산의 특징">모듈러 정수 연산</td>
<td data-label="결과를 검토할 때">값이 의도한 표현 범위 안에 있는지 확인해요.</td>
</tr>
<tr class="even">
<td data-label="방식">CKKS</td>
<td data-label="연산의 특징">실수·복소수의 근사 연산</td>
<td data-label="결과를 검토할 때">오차가 실제 판정에 영향을 줬는지 확인해요.</td>
</tr>
</tbody>
</table>
</div><h2 id="곱셈-순서가-계산-비용에-미치는-영향">곱셈 순서가 계산 비용에 미치는 영향</h2>
<p>계산할 때마다 배율을 줄이면 계속 곱할 수 있을 것 같지만, 여기에도 한계가 있어요. CKKS에서 리스케일링을 하면 보통 미리 준비한 모듈러스 체인의 한 단계를 사용하거든요.</p>
<p>그래서 곱셈을 총 몇 번 하는지와 함께 <strong>앞선 곱셈의 결과를 몇 번 연달아 쓰는지</strong>도 따집니다.</p>
<p><img src="/assets/img/he/depth.svg" alt="A, B, C, D를 차례로 곱하면 깊이가 3이고 두 쌍을 따로 곱한 뒤 합치면 깊이가 2입니다."></p>
<p>왼쪽은 앞선 결과가 나올 때까지 다음 곱셈이 기다려야 해요. 오른쪽은 A와 B를 곱하는 동안 C와 D도 곱할 수 있죠. 곱셈 횟수는 둘 다 세 번이지만, 가장 긴 경로의 곱셈 깊이는 3과 2로 달라집니다.</p>
<p>계산에 쓸 수 있는 단계가 부족할 때는 <strong>부트스트래핑</strong>으로 암호문을 갱신할 수 있어요. 서버가 원래 값을 읽지 않고도 계산을 더 이어 가는 방법입니다. 다만 앞서 반올림으로 잃은 자릿수까지 되살려 주지는 않아요.</p>
<h2 id="보안-점검에서는-복호화-권한부터-봅니다">보안 점검에서는 복호화 권한부터 봅니다</h2>
<p>처음에는 서버가 3과 5를 어떻게 더하는지가 궁금했어요. 그런데 점검하는 입장에서 구성도를 다시 보니, 결과를 돌려주는 구간이 더 눈에 들어왔습니다.</p>
<h3 id="비밀키가-없는-서버도-답을-읽을-수-있어요">비밀키가 없는 서버도 답을 읽을 수 있어요</h3>
<p>외부 서버에 비밀키가 없다고 해 볼게요. 그런데 그 서버의 계정으로 사내 복호화 서비스를 호출할 수 있다면요? 평문 응답까지 받을 수 있다면 키 파일을 직접 꺼낼 필요도 없어요.</p>
<p>그래서 키 보관 위치를 확인한 뒤에는 다음 기록을 연결해서 보려고 해요.</p>
<ul>
<li><strong>키의 용도</strong> — 외부에 전달한 키가 연산용 평가 키인지 복호화용 비밀키인지 구분해요.</li>
<li><strong>호출 권한</strong> — 서비스 계정별 권한 정책과 키 사용 이력을 대조해요.</li>
<li><strong>결과 전달</strong> — 평문을 받는 계정과 응답이 남는 로그의 범위를 확인해요.</li>
</ul>
<h3 id="복호화한-값이-8이면-계산도-맞을까요">복호화한 값이 8이면 계산도 맞을까요?</h3>
<p>3과 5를 더해도 8이고, 2와 6을 더해도 8이에요. 답 하나만으로는 서버가 요청한 입력을 썼는지 알 수 없습니다.</p>
<p>OpenFHE의 보안 문서에는 <em>honest-but-curious</em>라는 표현이 나와요. 참여자가 약속한 절차를 따르면서도 받은 자료에서 추가 정보를 알아내려 할 수 있다는 가정이에요.</p>
<p>같은 문서에서 다루는 IND-CPA는 암호문의 기밀성에 관한 개념입니다. 서버가 지정한 입력으로 약속한 계산을 수행했는지까지 증명하지는 않아요. 그런 보장이 필요하다면 입력과 계산 규칙을 먼저 확정하고, 검증 가능한 계산을 별도로 검토해야 합니다.</p>
<p>웹이나 앱을 외부에서 점검할 때 제가 직접 볼 수 있는 건 주로 요청과 응답이에요. 긴 문자열 하나만 보고 동형암호를 썼다고 판단하기는 어려워요. 반대로 화면에 평문 결과가 보인다고 해서 구현에 문제가 있다고 단정할 수도 없죠. 그 사용자가 원래 답을 읽도록 허가받은 사람일 수 있으니까요.</p>
<p>다음에 비슷한 구성을 만나면 데이터 흐름도에 두 곳을 표시해 보려고 해요. <strong>입력값이 마지막으로 보이는 곳, 그리고 계산 결과가 처음으로 보이는 곳.</strong> 그 두 지점 사이에서 어떤 계정이 평문을 읽을 수 있는지부터 확인하는 거예요.</p>
<h2 id="방송과-참고-자료">방송과 참고 자료</h2>
<ul>
<li><a href="https://www.youtube.com/watch?v=8wuBCBbOeGQ">EBS 〈취미는 과학〉 108화 · 암호, 왜 이렇게 자주 털리나?</a> — 2026년 11월 6일 방송</li>
<li><a href="https://eprint.iacr.org/2016/421">CKKS 원 논문 · Homomorphic Encryption for Arithmetic of Approximate Numbers</a></li>
<li><a href="https://github.com/microsoft/SEAL/blob/main/native/examples/5_ckks_basics.cpp">Microsoft SEAL · CKKS의 스케일과 리스케일링 예제</a></li>
<li><a href="https://openfhe-development.readthedocs.io/en/latest/sphinx_rsts/intro/security.html">OpenFHE · 보안 가정과 기밀성</a></li>
<li><a href="https://www.microsoft.com/en-us/research/publication/pinocchio-nearly-practical-verifiable-computation/">Microsoft Research · 검증 가능한 계산</a></li>
</ul>
</div>

<aside class="ai-notice" style="margin-top:2.5rem;padding-top:1.2rem;border-top:1px solid rgba(128,145,160,.35);font-size:.93rem;line-height:1.8"><strong>이 블로그의 AI 활용 안내</strong><br>글의 초안 작성과 문장 편집, 도표 제작에 ChatGPT를 활용해요. 글쓴이가 내용을 검토하고 공개할 버전을 결정해요.</aside>
