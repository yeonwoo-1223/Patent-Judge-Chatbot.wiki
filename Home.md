flowchart TD
  %% 이미지 업로드 & 유사도 검색 흐름
  subgraph IMG["📸 이미지 업로드 & 유사도 검색"]
    direction LR
    A[🖥️ 클라이언트<br/>이미지 선택 후 업로드] --> B[/upload_image<br/>엔드포인트/]
    B --> C[📂 저장: static/uploads/<br/>input.jpg]
    C --> D[🔍 img_model<br/>search_similar()]
    D --> E[🤖 ChatGPT 요약<br/>(gpt-3.5-turbo)]
    E --> F[🖥️ 클라이언트<br/>결과 표시]
  end

  %% 텍스트 질문 & 응답 흐름
  subgraph QA["💬 텍스트 질문 & 응답"]
    direction LR
    G[🖥️ 클라이언트<br/>질문 입력] --> H[/ask_bot<br/>엔드포인트/]
    H --> I[🧠 FAISS<br/>문서 유사도 검색]
    I --> J[🚀 ChatGPT 응답<br/>(gpt-3.5-turbo)]
    J --> K[🖥️ 클라이언트<br/>답변 표시]
  end
