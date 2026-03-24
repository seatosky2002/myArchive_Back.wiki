ERD Version 1:
이 erd는 MVP 단계 프로덕션을 위한 것. 

추후에 sns처럼 팔로우 기능, 댓글 달기 기능, 좋아요 기능을 위해서는 확장해야함. 
<img width="410" height="554" alt="image" src="https://github.com/user-attachments/assets/279310d8-a3dd-445e-9254-71edc5b470da" />



확장 하기 위해 정규화에 대해서 공부를 하였음. 제1정규화, 제2정규화, 제3정규화.


// [My Memory Map] 완성형 고도화 스키마 (Enum + Vertical Partitioning)

Project MyMemoryMap {
  database_type: 'PostgreSQL'
  Note: '프론트엔드 기능 명세와 100% 일치시킨 최종 스키마'
}

// --- 0. Enum 정의 (객관식 선택지 고정) ---

Enum mood_type {
  peaceful
  happy
  calm
  energetic
  sad
  excited
}

Enum weather_type {
  sunny
  cloudy
  rainy
  snowy
  night
  dawn
}

// --- 1. 독립 마스터 테이블 (주인님들) ---

Table users {
  id uuid [primary key, note: 'Supabase Auth ID']
  email varchar [unique, not null]
  nickname varchar [not null]
  profile_img_url text
  created_at timestamp [default: `now()`]
}

// --- 신규: 주소 마스터 테이블 ---
// 1. 행정 구역 마스터 (시/도, 시/군/구, 동/면/리)
Table address_regions {
  id uuid [primary key]
  province varchar [not null, note: '시/도 (ex: 서울특별시)']
  city_district varchar [not null, note: '시/군/구 (ex: 강남구)']
  town_neighborhood varchar [not null, note: '법정동/리 (ex: 역삼동)']
  admin_town varchar [note: '행정동 (ex: 역삼1동)']
}

// 2. 지번/도로명 상세 마스터 (특정 건물/필지 단위)
// 동일한 건물에 카페, 식당, 병원이 다 들어있어도 이 정보는 하나만 존재함
Table address_details {
  id uuid [primary key]
  region_id uuid [not null]
  
  road_address_name text [note: '도로명 주소 전체 (ex: 테헤란로 212)']
  address_name text [note: '지번 주소 전체 (ex: 역삼동 642-1)']
  
  main_address_no varchar [note: '본번 (ex: 642)']
  sub_address_no varchar [note: '부번 (ex: 1)']
}

// 3. 최종 장소 테이블
Table locations {
  id uuid [primary key]
  kakao_place_id varchar [unique]
  address_detail_id uuid [not null] // 상세 주소 참조
  
  place_name varchar [not null, note: '장소 이름 (ex: 멀티캠퍼스 역삼)']
  
  latitude float8 [not null]
  longitude float8 [not null]
  created_at timestamp [default: `now()` ]
}

// --- 관계 설정 ---
Ref: address_details.region_id > address_regions.id
Ref: locations.address_detail_id > address_details.id

// --- 2. 서비스 핵심 테이블 ---

// 가벼운 메타데이터 (사이드바 목록 & 지도 마커용)
Table memories {
  id uuid [primary key]
  user_id uuid [not null]
  location_id uuid [not null]
  category_id integer
  title varchar [not null]
  
  // 수정된 부분: Enum 적용
  mood mood_type [not null]
  weather weather_type [not null]
  
  visited_at timestamp [not null]
  created_at timestamp [default: `now()` ]
  updated_at timestamp [default: `now()` ]
}

// 무거운 데이터 (상세 패널 보기 & AI 검색용)
Table memory_details {
  memory_id uuid [primary key]
  content text [not null]
  content_embedding "vector(1536)" [note: 'OpenAI Embedding']
}

// --- 3. 부속 데이터 (종속군) ---

Table tags {
  id uuid [primary key]
  memory_id uuid [not null]
  name varchar [not null]
}

Table categories {
  id integer [primary key]
  user_id uuid [not null]
  name varchar [not null]
  color_code varchar [default: '#007AFF']
}

Table images {
  id uuid [primary key]
  memory_id uuid [not null]
  storage_url text [not null]
  created_at timestamp [default: `now()`]
}

Table chat_sessions {
  id uuid [primary key]
  user_id uuid [not null]
  query_text text [not null]
  ai_response text [not null]
  created_at timestamp [default: `now()`]
}

// --- 4. 관계 설정 (Relationships) ---

Ref: memories.user_id > users.id [delete: cascade]
Ref: memories.location_id > locations.id [delete: restrict]
Ref: memories.category_id > categories.id [delete: set null]
Ref: categories.user_id > users.id [delete: cascade]

// 1:1 관계 (수직 분할)
Ref: memory_details.memory_id - memories.id [delete: cascade]

// 부속 데이터 관련
Ref: tags.memory_id > memories.id [delete: cascade]
Ref: images.memory_id > memories.id [delete: cascade]
Ref: chat_sessions.user_id > users.id [delete: cascade]



제3정규화 진행한 코드임. 

<img width="1119" height="692" alt="image" src="https://github.com/user-attachments/assets/ba79d67d-23aa-49c2-b5af-994091eb611d" />
