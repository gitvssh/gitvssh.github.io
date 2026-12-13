---
title: "Gemini Transcribe 1, 원문과 정리본을 나누다"
description: "Gemini Transcribe 1의 발화 보존·정리 모드와 실시간·녹음 전사 조건, 가격을 살펴봅니다."
slug: "gemini-transcribe-1-verbatim-smart"
publishedAt: "2026-12-13T00:16:52.930181Z"
track: "news"
subtype: "release_announcement"
tags: ["AI", "Google", "음성 인식"]
audience: "builder"
readerOutcome: "Gemini Transcribe 1의 실시간·녹음 경로와 발화 보존·정리 모드를 구분하고 회의록 목적에 맞게 고른다."
contentFormats: ["comic", "article"]
freshnessStatus: "current"
reviewedAt: "2026-12-13"
reviewAfter: "2026-12-20"
cover: "./cover.webp"
coverAlt: "카솔이 녹음 중인 동료에게 읽기 좋은 회의록과 말한 내용의 차이를 묻는 만화"
sourceUrl: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
featured: false
draft: false
---

회의 녹음을 읽기 좋은 글로 바꿀 때는, 말한 표현을 남길지 정리할지 먼저 정해야 합니다. Google은 2026년 12월 10일 실시간용 Gemini Transcribe Live 1과 녹음용 Gemini Transcribe 1을 발표했습니다. 두 모델은 Google AI Studio와 Gemini API에서 사용할 수 있으며, 녹음 전사에서는 발화를 보존하는 `verbatim`과 읽기 편하게 다듬는 `smart`의 차이가 중요합니다.

글·해설: 다메카솔

## 실시간 통화와 저장된 녹음은 경로가 다릅니다

Live 1은 말하는 동안 오디오를 받아 텍스트로 돌려주는 모델입니다. 공식 문서는 Live API에서 임시 결과와 확정 결과를 전달한다고 설명하는데요. 이름에 Live가 붙어도 스스로 대답하고 업무를 처리하는 음성 비서와는 역할이 다릅니다. 전사 뒤에 어떤 답변이나 행동을 붙일지는 서비스가 설계해야 합니다.

녹음용 Transcribe 1은 저장된 파일을 처리합니다. 회의가 끝난 뒤 전체 기록을 만들거나, 특정 발언이 나온 위치를 찾아보는 용도에 맞죠. Google은 이전 전사 모델보다 정확도가 개선됐다고 설명하지만, 실제 서비스에서는 우리 녹음의 잡음과 고유명사에서 얼마나 잘 작동하는지가 중요합니다.

| 구분 | Live 1 | Transcribe 1 |
| --- | --- | --- |
| 입력 경로 | Live API, 8·16kHz PCM 스트림 | 파일 업로드 후 Interactions API |
| 주된 쓰임 | 통화 중 연속 전사 | 최대 8시간 녹음 전사 |
| 확인할 조건 | 임시·확정 결과 구분 | 화자 구분은 15분 미만 녹음에서 최대 8명 |
| 유료 표준 예상 비용 | 분당 약 0.0064달러 | 분당 약 0.0032달러 |

가격은 12월 13일 공식 요금표의 추정치입니다. 초당 오디오 25토큰과 분당 출력 텍스트 175토큰을 가정해 입력·출력 비용을 합친 값이라, 실제 출력량에 따라 달라집니다. 무료·유료 구간의 데이터 이용 조건도 다릅니다. 요금표는 무료 구간에서 제품 개선에 데이터를 사용할 수 있고 유료 구간에서는 사용하지 않는다고 안내하므로, 업무 녹음은 적용 구간과 조직의 업로드 기준부터 확인하는 편이 좋습니다.

## 말한 흔적을 남길까, 읽는 시간을 줄일까

녹음 전사의 기본 모드인 `verbatim`은 말한 표현을 남기며, 단어별 시각이나 화자 구분이 필요할 때 선택합니다. `smart`는 머뭇거림과 잘못 시작한 문장을 덜어내고, 말하다가 고친 내용을 반영해 읽기 좋게 정리합니다. Smart에서는 말로 편집·재작성·서식을 지시하는 기능도 기본으로 켜집니다.

예를 들어 제품 회의에서 “배포는 목요일, 아니 금요일로 하죠”라고 말했다고 해봅시다. 공유용 정리본에는 최종 날짜가 눈에 잘 들어오는 편이 편리합니다. 반대로 날짜를 바꾸게 된 대화를 되짚어야 한다면, 수정 전 표현과 앞뒤 발언까지 남은 기록이 필요하겠죠. 같은 녹음이어도 독자가 하려는 일이 다른 셈입니다.

![머뭇거리며 말하는 회의 장면에서 카솔이 헤드폰으로 원음을 확인하는 검토 장면으로 이어지는 만화](./page-01.webp)

## 다메카솔의 해석: 정리본과 확인용 기록을 나눠 두기

회의록 도구를 만든다면 ‘공유하기 좋은 초안’과 ‘발언을 다시 확인하는 기록’을 별도 결과로 다루는 편이 낫습니다. 정리본 옆에서 원음으로 돌아갈 수 있으면, 매끈한 문장 때문에 말의 맥락을 놓치는 일을 줄일 수 있거든요. 원문 중심 모드를 골라도 인식 오류 가능성은 남으므로, 일정·금액·담당자처럼 후속 행동을 바꾸는 내용은 원음과 대조해야 합니다.

처음 연결할 때는 전사 전체를 한꺼번에 자동 처리하기보다, 팀에서 자주 나오는 고유명사와 말을 고치는 장면이 담긴 짧은 녹음으로 비교해 볼 만합니다. 읽기 편한지, 필요한 표현이 남았는지, 다시 확인할 위치를 찾기 쉬운지 각각 보면 모델 선택과 화면 설계의 기준이 더 분명해집니다.

실시간 화면을 함께 만든다면 [임시 자막과 확정 결과를 나누는 이유](/posts/mai-streaming-transcript-final-boundary/)도 이어서 살펴보세요. 이번 모드 선택은 **무엇을 남길지**, 실시간 결과 구분은 **언제 확정할지**를 다루는 서로 다른 결정입니다.

## 출처

- [Google 공식 발표, 2026-12-10](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- [녹음 전사와 모드 문서](https://aistudio.google.com/docs/transcribe)
- [Live 전사 문서](https://aistudio.google.com/docs/live-api/live-transcribe)
- [Gemini API 요금표](https://aistudio.google.com/docs/pricing)

공식 발표와 문서를 바탕으로 정리했으며 독립적인 전사 정확도 측정은 포함하지 않았습니다. 회의 장면과 배포 날짜 대화는 이해를 돕기 위해 만든 예시입니다.

이 글의 본문과 이미지는 생성형 AI로 제작했습니다. 기획과 편집 기준은 다메카솔이 정했습니다.
