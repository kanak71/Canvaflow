# CanvaFlow 🎨

### 창작 콘텐츠 공유 및 유료 구독 SNS

CanvaFlow는 그림, 글, 영상을 게시하고 다른 사용자를 팔로우 할 수 있는 그림 공유 SNS 서비스입니다. 
콘텐츠 일부 혹은 전체를 선택적으로 유료로 판매할 수 있고 유료 컨텐츠는 사용자를 구독하거나 개별 구매할 시 열람할 수 있습니다.

> [팀 프로젝트 원본 저장소](https://github.com/404-vpdlwlfmfckwdmftndjqtdma/Drow_SNS_Project)

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 개발 기간 | 2026.07.08 ~ 2026.07.24 |
| 개발 인원 | 5명 |
| 개인 담당 영역 | 게시글 CRUD, 메인 피드, 미디어 업로드 연동, 게시글 렌더링 구조 |

## 전체 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Backend | Java 21, Spring Boot, Spring Data JPA, Spring Security |
| Database | PostgreSQL |
| Frontend | Next.js, React, TypeScript |
| Media / Infra | Cloudinary, Docker |
| Collaboration | Git, GitHub |

## 주요 기능 — 팀 전체

- 회원 인증 및 프로필 관리
- 게시글 작성·조회·수정·삭제, 이미지·영상 첨부 및 태그 검색
- 팔로우, 좋아요, 댓글 및 알림
- 콘텐츠 유료 구독·개별 구매와 열람 권한 관리
- 열람 권한에 따른 텍스트·이미지 블러 처리

## 개인 담당 기능

### 1. 게시글 CRUD

- 게시글 작성·목록·상세·수정·삭제 API 구현
- 게시글의 텍스트, 이미지·영상, 태그 데이터 저장 및 조회
- 작성자 확인 후 수정·삭제 처리, 삭제된 게시글 조회 제외

### 2. 메인 피드 조회

- 전체 게시글을 보여주는 메인 피드 API 구현
- 팔로우한 사용자와 본인의 게시글을 먼저 보여주고, 각 그룹 내에서는 최신순 정렬
- 작성자 프로필과 첨부 미디어를 모아 게시글 응답 데이터 구성
- 미디어 및 작성자 정보를 게시글마다 반복 조회하지 않도록 일괄 조회 방식 적용

### 3. 게시글 렌더링 및 도메인 연동

- `PostViewAssembler`로 피드·상세 조회의 응답 조립과 콘텐츠 가공 로직 분리
- `PostExtension`을 통해 텍스트 블러와 이미지 블러 기능 연동
- 구독·구매 권한에 따라 원문 또는 가공된 콘텐츠를 반환하도록 처리
- `FollowingPolicy`, `PostReader` 등 공개 인터페이스를 활용해 다른 도메인의 내부 구현에 대한 직접 의존을 줄임

## 구현하면서 고민한 점

### 피드와 상세 화면에서 같은 방식으로 콘텐츠 보여주기

일반 게시글과 달리 유료 콘텐츠는 누가 조회하는지에 따라 보여줄 내용이 달라집니다. 피드와 상세 조회에서 각각 블러 처리를 구현하면 처리 방식이 달라질 수 있어, 게시글 응답을 만드는 과정을 `PostViewAssembler`로 모았습니다.

텍스트/이미지 블러 기능은 `PostExtension` 구현체로 분리했습니다. 게시글 서비스는 각 기능의 내부 저장 구조를 알지 않고, 필요한 확장 기능을 호출하는 방식으로 구성했습니다.

또한 목록 조회 시 게시글마다 미디어나 작성자 정보를 따로 가져오지 않도록 데이터를 모아서 조회했습니다.

## 관련 코드

- [PostController](backend/src/main/java/com/canvasflow/post/controller/PostController.java) — 게시글 API
- [PostService](backend/src/main/java/com/canvasflow/post/service/PostService.java) — 게시글 CRUD 및 메인 피드
- [PostRepository](backend/src/main/java/com/canvasflow/post/repository/PostRepository.java) — 피드 정렬·조회 쿼리
- [PostViewAssembler](backend/src/main/java/com/canvasflow/post/service/PostViewAssembler.java) — 게시글 응답 조립 및 렌더링
- [PostExtension](backend/src/main/java/com/canvasflow/post/PostExtension.java) — 기능 확장 인터페이스

---
