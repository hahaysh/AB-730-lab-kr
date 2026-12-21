---
title: AB-730 1일 실습
permalink: index.html
layout: home
---

## <a id="overview"></a>개요

Microsoft 365 Copilot으로 **Contoso 전자 '고객 혁신 서밋'**을 준비하는 실습입니다. 모듈 발표 후 같은 번호의 Lab을 진행하고, 앞 실습의 결과물을 다음 실습에서 이어 씁니다.

> **참고:** 시작하기 전에 [공통 준비](setup.md)를 완료하세요.

## 이 가이드 사용법

각 Lab은 **작업 → 단계** 순서입니다. 프롬프트는 코드 상자에서 복사하고, **결과 확인**을 보며 진행하세요. 앞 Lab의 결과물이 없으면 해당 Lab의 **시작 전에 필요한 것**에서 백업 파일을 받으면 됩니다.

## 오늘의 시나리오

여러분은 Contoso 전자의 **고객 혁신 서밋** 준비 TF입니다. Lab 4에서 만든 **서밋 기획 브리핑**을 Lab 5~8에서 이어서 활용합니다.

## 실습 목록

{% assign labs = site.pages | where_exp: "page", "page.lab.title" | sort: "url" %}
{% for activity in labs %}
[{{ activity.lab.title }}]({{ activity.url | relative_url }})<br>
{{ activity.lab.description }}<br>
<span class="meta-grey">모듈 {{ activity.lab.module }} · {{ activity.lab.module_title }} · {{ activity.lab.type }}</span>

---

{% endfor %}

## 실습 순서

모듈 발표와 같은 번호의 Lab 실습을 번갈아 진행합니다.

| 순서 | 구분 | 내용 |
|---|---|---|
| 1 | 오프닝 | 과정 소개, 시나리오, [시작 전 공통 준비](setup.md#시작-전-공통-준비)([실습 파일 준비](setup.md#실습-파일-준비) 포함) |
| 2 | 모듈 1 발표 | 업무에서 생성형 AI 활용 준비 |
| 3 | 실습 | [Lab 1. 생성형 AI, 안전하게 쓰기 시작](Instructions/Lab01.md) |
| 4 | 모듈 2 발표 | Microsoft Copilot Chat의 작동 방식 살펴보기 |
| 5 | 실습 | [Lab 2. Copilot Chat 둘러보기와 첫 대화](Instructions/Lab02.md) |
| 6 | 모듈 3 발표 | 최적의 결과를 위한 효과적인 프롬프트 작성 |
| 7 | 실습 | [Lab 3. 효과적인 프롬프트와 나만의 Copilot 설정](Instructions/Lab03.md) |
| 8 | 모듈 4 발표 | Microsoft Copilot Chat으로 더 스마트하게 일하기 |
| 9 | 실습 | [Lab 4 Part A. Copilot Chat으로 고객 혁신 서밋 기획하기](Instructions/Lab04.md) (작업 1~5) |
| 10 | 실습 | [Lab 4 Part B. 에이전트 사용하고 직접 만들기](Instructions/Lab04.md) (작업 6~10) |
| 11 | 모듈 5 발표 | Microsoft Copilot으로 비즈니스 콘텐츠 초안 작성 및 다듬기 |
| 12 | 실습 | [Lab 5. Word·PowerPoint·Outlook으로 콘텐츠 완성하기](Instructions/Lab05.md) |
| 13 | 모듈 6 발표 | Microsoft Copilot을 사용한 데이터 분석 및 시각화 |
| 14 | 실습 | [Lab 6. Excel Copilot과 분석가로 데이터 분석하기](Instructions/Lab06.md) |
| 15 | 모듈 7 발표 | Microsoft Copilot을 사용한 회의 및 공동 작업 관리 |
| 16 | 실습 | [Lab 7. 회의 준비부터 후속 조치, Pages·전자 필기장 협업](Instructions/Lab07.md) |
| 17 | 모듈 8 발표 | Copilot Cowork로 더 많은 작업 완료 |
| 18 | 실습·강사 시연 | [Lab 8. Copilot Cowork에 일 맡기기](Instructions/Lab08.md) |
| 19 | 마무리 | 오늘의 결과물 정리, 내 업무 적용, Q&A |

## 오늘 만드는 파일과 다시 쓰는 곳

| 결과물 | 만드는 곳 | 다시 쓰는 곳 | 없을 때 |
|---|---|---|---|
| 실습 파일 '서밋 고객 데이터'(원재료) | [실습 파일 준비](setup.md#실습-파일-준비)에서 올림 | Lab 6 작업 1 | [내려받기](https://github.com/hahaysh/AB-730-lab-kr/raw/main/files/%EC%84%9C%EB%B0%8B%20%EA%B3%A0%EA%B0%9D%20%EB%8D%B0%EC%9D%B4%ED%84%B0.xlsx) |
| 실습 파일 'Contoso IT 정책' | [실습 파일 준비](setup.md#실습-파일-준비)에서 올림 | Lab 4 확장 2~4 | [내려받기](https://github.com/hahaysh/AB-730-lab-kr/raw/main/files/Contoso%20IT%20%EC%A0%95%EC%B1%85.docx) |
| 사용자 지정 지침 | Lab 3 작업 2 | 이후 모든 실습 | Lab 3 작업 2를 다시 합니다 |
| 프롬프트 랩의 '서밋 일정표' 프롬프트 | Lab 3 작업 4 | Lab 4 작업 2 | Lab 3 작업 4를 다시 합니다 |
| 서밋 세션 제목·설명 | Lab 4 작업 1 | Lab 4 작업 6 | Lab 4 작업 1을 다시 합니다 |
| '서밋 기획 브리핑' Word 파일 | Lab 4 작업 3 | Lab 4 작업 8, Lab 5, Lab 7, Lab 8 | [완성본 내려받기](https://github.com/hahaysh/AB-730-lab-kr/raw/main/files/backup/%EC%84%9C%EB%B0%8B%20%EA%B8%B0%ED%9A%8D%20%EB%B8%8C%EB%A6%AC%ED%95%91.docx) |
| '고객 혁신 서밋 준비 허브' Page | Lab 4 작업 5 | Lab 7 작업 4, 5 | [Lab 7](Instructions/Lab07.md)의 '시작 전에 필요한 것' 안내대로 다시 만듭니다 |
| '서밋 경영진 보고' 발표자료 | Lab 5 작업 3 | Lab 7 작업 5, Lab 8 | [완성본 내려받기](https://github.com/hahaysh/AB-730-lab-kr/raw/main/files/backup/%EC%84%9C%EB%B0%8B%20%EA%B2%BD%EC%98%81%EC%A7%84%20%EB%B3%B4%EA%B3%A0.pptx) |
| '서밋 고객 데이터' 분석 결과(요약 시트, 감정 열, 차트, 평균단가 열) | Lab 6 작업 1~5 | Lab 6 작업 6, Lab 7 작업 5 | [완성본 내려받기](https://github.com/hahaysh/AB-730-lab-kr/raw/main/files/backup/%EC%84%9C%EB%B0%8B%20%EA%B3%A0%EA%B0%9D%20%EB%8D%B0%EC%9D%B4%ED%84%B0.xlsx) |
| '서밋 준비 점검' 회의 | Lab 7 작업 2 | Lab 7 작업 3, Lab 8 | [Lab 7 작업 2](Instructions/Lab07.md#작업-2-outlook에서-회의-예약하기)의 프롬프트로 다시 만듭니다 |

> **참고:** 완성본(백업)은 앞 Lab의 결과물이 없을 때만 씁니다. 내려받은 파일을 OneDrive **내 파일**에 올리고, 같은 이름의 파일이 이미 있다는 창이 나오면 **바꾸기**를 클릭합니다. 완성본에는 '실습용 가상 데이터' 표시가 들어 있습니다. 전체 목록은 [files 폴더](https://github.com/hahaysh/AB-730-lab-kr/tree/main/files)에서 볼 수 있습니다.
