# n8n-summarization

Google Form으로 수집한 사용자 피드백을 자동으로 요약하고, Notion에 기록하는 자동화 시스템



## 워크플로우 개요
```
[1] Google Form 제출
    ↓
[2] Google Sheet에 자동 저장됨
    ↓
[3] n8n Trigger로 감지
    ↓
[4] 응답 내용 → OpenAI GPT-4o-mini로 요약
    ↓
[5] Notion API로 원본 + 요약 저장
```

![워크플로우 다이어그램](images/workflow.png)

## 사용 방법

1. **n8n 실행 준비**<br>
   n8n이 실행 가능한 환경이 필요합니다. 여기서는 Docker 기반 로컬 실행을 기준으로 설명합니다.
2. **API 토큰 준비**<br>
    다음 API들의 인증 토큰이 필요합니다:
   - Google Project (google drive API, google sheets API 포함)
   - OpenAI API
   - Notion API
3. **n8n을 Docker로 실행**<br>
   아래 명령어를 통해 n8n을 로컬에서 실행하세요:
```bash
docker volume create n8n_data
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```
4. **n8n 접속**<br>
   `http://localhost:5678` 로 접속해주세요.
5. **워크플로우 생성**<br>
   새로운 워크플로우를 만들고, 제공된 `n8n.json` 파일의 내용을 붙여넣어 설정을 불러옵니다.
6. **n8n에 API 자격 정보 설정**<br>
   각 노드에서 요구하는 대로 위 API 토큰을 설정해 주세요.