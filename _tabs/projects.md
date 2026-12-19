---
title: 프로젝트
icon: fas fa-code-branch
order: 5
---

## 진행 중인 개인 프로젝트

### LiteLauncher · Windows

자주 쓰는 프로그램을 한곳에서 실행하기 위한 런처입니다. 바로가기를 분류하고 옮기는 과정과 시작할 때의 메모리 사용량에 관심을 두고 있습니다.

### MangaLens · 브라우저 확장

이미지 속 대사를 번역하기 위해 브라우저 확장과 로컬 번역 서버를 연결하는 프로젝트입니다. 확장 프로그램에서 보낸 요청을 서버가 어떻게 식별하는지도 함께 살펴봅니다.

## 프로젝트 개발 기록

{% assign entries = site.posts | where_exp: "item", "item.tags contains 'project'" %}
{% for entry in entries %}
- [{{ entry.title }}]({{ entry.url | relative_url }})
{% else %}
개발 기록을 공개하면 이곳에 날짜순으로 표시됩니다.
{% endfor %}
