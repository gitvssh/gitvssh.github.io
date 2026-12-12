---
title: "GPT-6.3 Astra, 소리와 동작을 함께 읽다"
description: "GPT-6.3 Astra의 소리·영상 이해 변화와 API 입력 경로, 파일 제한을 살펴봅니다."
slug: "gpt-63-astra-audio-video"
publishedAt: "2026-12-12T00:09:18.970118Z"
track: "news"
subtype: "release_announcement"
tags: ["AI", "OpenAI", "멀티모달"]
audience: "builder"
readerOutcome: "GPT-6.3 Astra의 소리·영상 이해 변화와 API 입력 경로 및 검토할 조건을 구분한다."
contentFormats: ["comic", "article"]
freshnessStatus: "current"
reviewedAt: "2026-12-12"
reviewAfter: "2026-12-19"
cover: "./cover.webp"
coverAlt: "카솔과 동료가 문이 움직이는 영상에서 소리와 동작을 함께 살펴보는 만화"
sourceUrl: "https://openai.com/index/introducing-gpt-6-3-astra/"
featured: false
draft: false
---

영상에서 무슨 말이 나왔는지뿐 아니라, **어떤 소리가 어떤 움직임과 함께 났는지** AI에 물을 수 있게 됐습니다. OpenAI는 2026년 12월 11일 GPT-6.3 Astra를 공개하며 소리·영상 이해 기능을 ChatGPT와 Codex에 순차 제공한다고 밝혔습니다. 개발자는 Responses API에서 녹음을 직접 넣거나 영상 분석 도구를 연결할 수 있습니다.

글·해설: 다메카솔

## 자막 밖에도 단서가 있다

OpenAI는 기존 모델의 녹음·영상 분석이 받아쓰기나 개별 화면 추출 같은 도구에 의존했다고 설명합니다. 새 Astra는 소리 자체를 처리해 말투와 배경음을 살피고, 영상 속 움직임과 소리가 맞물리는 관계도 읽도록 설계됐습니다. 필요한 구간을 더 촘촘한 화면 간격으로 다시 보거나 짧은 대화를 재청취할 수 있다는 설명이죠.

예를 들어 사무실 문에서 간헐적으로 소리가 나는 상황을 생각해 볼까요. “문을 열었다”는 자막과 닫힌 문 사진 한 장으로는 손잡이를 돌릴 때인지, 문짝이 움직일 때인지 구분하기 어렵습니다. 영상과 소리를 함께 살피면 어느 시점부터 다시 확인할지 질문을 더 구체적으로 만들 수 있습니다.

## API에서는 녹음과 영상의 경로가 다르다

음성 이해 문서의 `input_audio`는 녹음을 질문의 입력으로 전달합니다. 말뿐 아니라 음악과 주변 소리도 분석 대상이며, 파일을 업로드하거나 인라인 데이터로 보낼 수 있습니다. 전체 받아쓰기가 목적이면 별도의 전사 기능을 쓰도록 안내하고 있어요.

영상은 `video_read` 도구를 통해 시간 구간과 초당 화면 수를 골라 살펴봅니다. 서버에 파일을 올리는 방식과, 원본을 자기 저장소에 두고 앱이 요청된 화면·오디오를 보내는 방식이 있습니다. 후자도 필요한 자료가 분석 요청에 전달되는 구조이므로, 원본 보관 위치와 전송 범위를 따로 설계해야 합니다.

| 항목 | 12월 12일 확인한 공식 안내 |
| --- | --- |
| 제공 범위 | ChatGPT·Codex의 Plus·Pro·Business·Edu·Enterprise에 순차 제공, API 모델은 `gpt-6.3-astra` |
| 녹음 길이 | 녹음 하나당 최대 20분 |
| 녹음 용량 | 업로드 100 MiB, 인라인 데이터 50 MiB, 요청 전체의 디코딩된 오디오 64 MiB 한도 |
| 기본 텍스트 요금 | Standard·짧은 컨텍스트 기준 100만 토큰당 입력 8달러, 캐시 입력 0.40달러, 출력 40달러 |

압축 파일 크기와 디코딩된 오디오 크기는 서로 다릅니다. 업로드가 가능한 파일도 전체 요청의 오디오 한도를 넘을 수 있죠. 오디오 과금에는 분당 입력 토큰 1,200개가 적용되며, 긴 컨텍스트와 Fast 모드는 별도 요율이므로 위 표만으로 영상 전체의 비용을 계산하면 안 됩니다.

![문 사진만 보며 고민하던 카솔이 영상 속 움직임과 소리를 함께 확인하는 전후 장면](./page-01.webp)

## 좋은 질문은 확인할 순간을 남긴다

다메카솔이 이 변화에서 주목하는 지점은 긴 녹화물의 요약보다 **다시 볼 구간을 찾는 일**입니다. 앞의 문 사례라면 “고장 원인을 단정해 줘”보다 “소리가 시작된 시각과 그때 움직인 부분을 알려 줘”가 다음 확인으로 이어지기 쉽습니다. 소리가 문에서 났는지 주변 물건에서 났는지는 원본을 재생해 살펴야 하고요.

검토 결과를 팀에 넘길 때도 관찰한 소리·동작, 해당 시각, 추정한 원인을 나눠 적으면 도움이 됩니다. “문이 움직이는 동안 소리가 들린다”와 “경첩이 고장 났다”는 서로 다른 수준의 설명이거든요. 앞 문장은 다시 볼 위치를 알려 주지만, 뒤 문장은 추가 확인이 필요한 판단입니다.

첫 적용 범위는 짧고 내용이 익숙한 녹화물로 잡아 볼 만합니다. 사람이 이미 알고 있는 장면을 제대로 찾아오는지, 시각이 어긋나거나 없던 소리를 덧붙이지 않는지 확인한 뒤 다루는 길이와 종류를 늘리는 방식입니다. 이전 세대의 역할 구분은 [GPT-6.2 Astra와 Sol 해설](/posts/gpt-62-astra-sol-work/)에서 이어 볼 수 있습니다.

## 출처

- [OpenAI, Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) — 발표 내용과 순차 제공 범위.
- [OpenAI Model Release Notes, 2026년 12월 11일](https://help.openai.com/en/articles/9624314-model-release-notes) — API 출시 날짜.
- [GPT-6.3 Astra 모델 문서](https://developers.openai.com/api/docs/models/gpt-6.3-astra) — 모델 ID와 처리 방식별 요금.
- [Audio understanding](https://developers.openai.com/api/docs/guides/audio-understanding) — 녹음 입력·용량·과금 조건.
- [Video understanding](https://developers.openai.com/api/docs/guides/tools-video-understanding) — 시간 구간 조회와 서버·클라이언트 처리 방식.

공식 발표와 문서를 해설했으며 별도 모델 실행·정확도 측정은 포함하지 않았습니다. 문 점검 사례와 만화는 설명을 위해 구성했고 실제 Astra 출력이나 제품 화면을 재현하지 않았습니다.

이 글의 본문과 이미지는 생성형 AI로 제작했습니다. 기획과 편집 기준은 다메카솔이 정했습니다.
