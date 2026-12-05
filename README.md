<div align="center">
  <img width="100%" alt="SOONPICK! 배너" src="https://github.com/user-attachments/assets/2a11aa24-af4b-4fa1-bc4d-64ecee36c195" />
  <br /><br />
  <h3>내 기숙사 생활의 완벽한 시작, 나와 꼭 맞는 룸메이트 매칭 플랫폼</h3>
  <h1>🏠 SOONPICK! (순픽)</h1>
  <p><strong>순천향대 룸메이트 매칭 플랫폼</strong><br />기숙사 지도에서 동 선택 → 룸메이트 구인글 확인 → 1:1 채팅 및 성사까지 한 번에!</p>
  <br />
  <a href="https://gen-pascal.github.io/opensw7/SOONPICK__.html">
    <img src="https://img.shields.io/badge/🔗_SOONPICK!_서비스_바로가기-2563EB?style=for-the-badge&logoColor=white" alt="SOONPICK! 링크 바로가기" />
  </a>
</div>

<br />

## 📌 01. 프로젝트 정보

### 📖 프로젝트 소개
**SOONPICK!** 은 순천향대학교 기숙사 신입생·재학생이 나와 생활 패턴이 맞는 룸메이트를 직접 찾을 수 있도록 만든 웹 서비스입니다.
* **기숙사별 맞춤 탐색:** 학성사 1·2·3, 향설생활관 1·2·3관 중 거주 예정인 기숙사를 골라 해당 기숙사의 구인글만 모아볼 수 있습니다.
* **핵심 생활 정보 표준화:** 흡연 여부, 취침·기상 시간, 코골이·이갈이·잠꼬대, 침대 층 선호, 벌점 이력 등 룸메이트 선택에 실제로 중요한 정보를 한눈에 볼 수 있습니다.
* **단계적 익명성 보장:** 상대에게는 학번·학과만 공개되고, 1:1 채팅을 시작할 때에만 이름·나이·성별이 상호 공개됩니다.
* **상태 관리:** 룸메이트가 정해지면 내가 쓴 글을 `구인 완료`로 바꿀 수 있습니다.

| 항목 | 내용 |
| :--- | :--- |
| **개발 기간** | 2026. 10. 25 ~ 2026. 12. 05 |
| **개발진** | 2026-2학기 오픈소스SW활용 수강생 (`고태영` \| `김지환` \| `서승빈` \| `허철`) |
| **대상** | 순천향대학교 SRC 기숙사 입사 예정자 |

### 🌐 배포 주소

| 구분 | 주소 |
| :--- | :--- |
| **웹사이트** | https://gen-pascal.github.io/opensw7/SOONPICK__.html |
| **백엔드 (SUPABASE)** | `https://<project-ref>.supabase.co` |

### 👥 팀 소개
| 프로필 | 이름 | 소속 | 역할 | GitHub |
| :---: | :---: | :---: | :--- | :---: |
| <img src="https://github.com/user-attachments/assets/740629a4-5725-4561-99af-1dcd760c109f" width="120" height="150" alt="고태영" /> | **고태영** | 순천향대학교<br />메타버스&게임학과 | • 서비스 총괄 기획<br />• Supabase 기반 백엔드/웹 개발 | [@bonobono-kty](https://github.com/bonobono-kty) |
| <img src="https://github.com/user-attachments/assets/2f2730f2-77bd-44e4-ba90-7fd7441b1904" width="120" height="150" alt="김지환" /> | **김지환** | 순천향대학교<br />메타버스&게임학과 | • 서비스 방향성 및 개요 정립<br />• 프로젝트 기획서 작성 | [@Kjh-0411](https://github.com/Kjh-0411) |
| <img src="https://github.com/user-attachments/assets/770abdbf-a5c7-48ec-863d-55e9b7da295a" width="120" height="150" alt="서승빈" /> | **서승빈** | 순천향대학교<br />메타버스&게임학과 | • GitHub 기반 코드 형상 관리<br />• Kakao Map API 기능 구축 | [@gen-pascal](https://github.com/gen-pascal) |
| <img src="https://github.com/user-attachments/assets/a8668f17-54f9-4e93-bd9a-bfd8330baeff" width="120" height="150" alt="허철" /> | **허철** | 순천향대학교<br />메타버스&게임학과 | • 사용자 중심 UI/UX 설계<br />• 핵심 기능 구체화 및 검증 | [@ferricvii](https://github.com/ferricvii) |

<br />

## 🚀 02. 시작 가이드

### 요구 사항
별도의 빌드 과정이 없는 단일 HTML 파일 프로젝트입니다.
* 최신 버전의 웹 브라우저 (Chrome, Safari, Edge 등)
* Supabase 프로젝트 (무료 플랜 가능)
* Kakao Developers JavaScript 키 (지도 표시용)
* *(선택)* 로컬 서버 실행용 Node.js 18+ 또는 Python 3.8+

### 설치 및 실행
```bash
# 1. 저장소 clone
$ git clone [https://github.com/gen-pascal/opensw7.git](https://github.com/gen-pascal/opensw7.git)
$ cd opensw7
# 2. 로컬 서버로 실행 (택1)
$ python3 -m http.server 5500
# 또는
$ npx serve
```
브라우저에서 http://localhost:5500으로 접속합니다.
### 환경 설정
`index.html` 안의 아래 값을 본인의 키로 교체해주세요.

| 위치 | 값 | 설명 |
| :--- | :--- | :--- |
| `SUPABASE_URL` | `https://<project-ref>.supabase.co` | Supabase 프로젝트 URL |
| `SUPABASE_KEY` | `<anon public key>` | Supabase anon 키 |
| `카카오맵 appkey` | `<JavaScript 키>` | Kakao Developers에서 발급, 사용할 웹 도메인 등록 필수 |

### Supabase 테이블 구성
Supabase SQL Editor에서 아래를 실행해 테이블을 준비합니다. *(컬럼 타입은 예시이며 프로젝트에 맞게 조정하세요)*

```sql
-- 회원
create table users (
  username text primary key,
  password text not null,
  realname text,
  age int,
  gender text,          -- 'male' | 'female'
  student_id text,      -- 입학년도 두 자리 (예: 26)
  department text
);

-- 룸메이트 구인글
create table posts (
  id bigint generated always as identity primary key,
  created_at timestamptz default now(),
  dormitory text,
  user_id text references users(username),
  realname text,
  age int,
  gender text,
  is_smoker boolean,
  snoring boolean,
  teeth_grinding boolean,
  sleep_talking boolean,
  penalty_details text,
  bed_preference text,  -- 'up' | 'down' | 'any'
  sleep_time text,
  wake_time text,
  description text,
  is_matched boolean default false -- false: 구인 중 / true: 구인 완료
);

-- 1:1 채팅 메시지
create table messages (
  id bigint generated always as identity primary key,
  created_at timestamptz default now(),
  sender_username text,
  receiver_username text,
  content text,
  is_read boolean default false
);
```

<br />

## 🛠 03. 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **Frontend** | <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" /> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" /> |
| **Backend / DB** | <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" /> |
| **External API** | <img src="https://img.shields.io/badge/Kakao_Map_API-FFCD00?style=for-the-badge&logo=kakao&logoColor=black" /> |
| **Font** | <img src="https://img.shields.io/badge/Pretendard-111827?style=for-the-badge&logoColor=white" /> |
| **Communication** | <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /> |

<br />

## 📱 04. 화면 구성

| 기숙사 지도 | 구인글 목록 |
| :---: | :---: |
| <img alt="image" src="https://github.com/user-attachments/assets/8519f4ed-28b1-4100-9be0-1ebbcfdd1d5e" width="260" /> | <img alt="image" src="https://github.com/user-attachments/assets/62a712de-5b09-4142-b4ea-0b7c3589198f" width="260" /> |
| 지도에서 기숙사를 선택 | 선택한 기숙사의 구인글 확인 |

<br />

| 글 작성 | 필터 |
| :---: | :---: |
| <img alt="image" src="https://github.com/user-attachments/assets/1228b3de-9e47-42ec-9cb8-7dd2a74b2c96" width="260" /> | <img alt="image" src="https://github.com/user-attachments/assets/d3d9b178-33cd-47f4-b133-2f80ab38826f" width="260" /> |
| 생활 습관과 희망 사항을 입력 | 흡연·수면 습관·취침/기상 시간 |

<br />

| 1:1 채팅 | 내 정보 · 내가 쓴 글 |
| :---: | :---: |
| <img alt="image" src="https://github.com/user-attachments/assets/e056cf93-8403-4990-bea4-2322b9e1e628" width="260" /> | <img alt="image" src="https://github.com/user-attachments/assets/50aec34c-1d14-498a-90db-2b9e63789d06" width="260" /> |
| 상대방과 실시간으로 대화 | 내 정보 확인, 구인 중 / 구인 완료 전환 |

<br />

## ✨ 05. 주요 기능

- **📍 기숙사 지도 선택**
  - 카카오맵 위에 6개 기숙사(학성사 1·2·3, 향설생활관 1·2·3관)가 표시되고, 선택 시 해당 기숙사의 글만 볼 수 있습니다.
  - 기숙사별 입사 가능 성별이 정해져 있어, 본인 성별에 맞는 기숙사에만 글을 쓸 수 있습니다.
- **📝 룸메이트 구인글**
  - 흡연 여부·침대 층 선호·취침/기상 시간·코골이/이갈이/잠꼬대·벌점 내역·추가 희망 사항을 작성합니다.
  - 카드에는 작성자의 학번·학과만 노출되어 익명성을 유지합니다.
- **🔎 필터·정렬**
  - 흡연, 코골이, 이갈이, 잠꼬대, 침대 층, 취침·기상 시간 범위로 원하는 조건만 골라볼 수 있습니다.
  - 최신순/오래된순 정렬을 지원합니다.
- **💬 1:1 채팅**
  - 글에서 바로 채팅을 시작하며, 시작 전 프로필 공개 안내에 동의해야 합니다.
  - 읽지 않은 메시지 알림 배지, 읽음 표시, 날짜 구분선을 제공합니다.
- **🙋 내 정보 / 내가 쓴 글**
  - 아이디, 학번, 학과, 성별, 나이를 확인하고 비밀번호를 변경할 수 있습니다.
  - 내가 쓴 글을 전체 글 목록과 같은 카드 모양으로 보고, 구인 중/구인 완료 상태를 바꿀 수 있습니다.
  - 구인 완료로 바꾼 글은 전체 글 목록에서 채팅 버튼이 "구인 완료"로 비활성화됩니다.
- **📱 모바일 최적화**
  - 하단 탭(지도/전체글/글쓰기/채팅/내 정보)으로 앱처럼 사용할 수 있습니다.

<br />

## 🏗 06. 아키텍처

- 별도 서버 없이 브라우저가 `supabase-js`로 Supabase와 직접 통신합니다.
- 채팅은 2초 간격 폴링으로 새 메시지를 가져옵니다.
- 로그인 정보는 브라우저 `localStorage`에 보관됩니다.

<br />

## 📬 07. 기타

**SOONPICK!** 에 대한 문의, 버그 제보, 협업·제안은 아래 대표 개발자 메일로 연락 주시면 확인 후 답변드리겠습니다.

- **📧 Email:** `kotaeyoung07@naver.com`
