# 📂 프로젝트 문서

## ⚙️ 기능별 필요한 라이브러리

| 구분                   | 라이브러리                          | 용도                                          |
|-----------------------|------------------------------------|-----------------------------------------------|
| **백엔드**             | `Flask`                             | 웹 서버 프레임워크                            |
|                       | `python-dotenv`                     | 환경변수 로딩                                 |
|                       | `langchain-community`               | FAISS 벡터스토어 로드                         |
|                       | `langchain-openai`                  | OpenAIEmbeddings                              |
|                       | `openai`                            | ChatGPT API 호출                              |
| **이미지 처리 &유사도** | `torch` `torchvision` `PIL`         | ResNet50-기반 특징 추출, 이미지 입출력        |
|                       | `scikit-learn`                      | 코사인 유사도 계산                            |
| **크롤러**             | `selenium` `webdriver-manager`       | 판례/PDF 크롤링 (동적 페이지)                 |
|                       | `requests`                          | OpenAPI 호출 (출원번호, 이미지 URL 수집)      |
|                       | `xml.etree.ElementTree`             | XML 응답 파싱                                 |
| **프론트엔드**         | (순수) `HTML` `CSS` `JavaScript`     | 채팅 UI, AJAX 요청, 이미지 갤러리 표현        |
| **기타**               | `json` `os` `re` `time`             | 파일 I/O, 정규식, 지연 처리 등                |

---

## 🏗️ 아키텍처 다이어그램

![Architecture Diagram](images/architecture.png)

<details>
<summary>Mermaid 소스 보기</summary>

```mermaid
flowchart TB
  subgraph Client
    A[🖥️ Client Browser]
  end
  subgraph Server[🚀 Flask App]
    direction TB
    B[/GET  /<br/>index.html/]
    C[/POST /upload_image/]
    D[/POST /ask_bot/]
    E[img_model<br/>ResNet50 유사도]
    F[FAISS 벡터 검색]
    G[OpenAI Chat API]
    H[static/uploads/<br/>static/find_similar_images]
  end

  %% 이미지 업로드 흐름
  A -->|1) 이미지 업로드| C
  C -->|2) 파일 저장| H
  C -->|3) search_similar| E
  E -->|4) JSON 결과| C
  C -->|5) 요약 → Chat| G
  G -->|6) 응답(JSON)| A

  %% 질문 플로우
  A -->|1) 질문 전송| D
  D -->|2) FAISS 검색| F
  F -->|3) ChatGPT| G
  G -->|4) 응답(JSON)| A
