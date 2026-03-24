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



1. 주소 데이터 계층화 (Address Normalization)
기존 locations에 텍스트로 저장되던 주소를 address_regions, address_details로 분리하여 3단계 정규화를 적용했습니다.

지역별 쿼리 최적화: 시/도, 시/군/구 단위의 행정 구역 필터링 및 통계 추출 시 문자열 파싱 없이 고속 조회가 가능합니다.

데이터 일관성: 동일 지번/도로명 내 다수 장소(장소 A, B)가 존재하더라도 마스터 주소 정보를 공유하여 데이터 중복을 방지합니다.

2. 메모리 테이블 수직 분할 (Vertical Partitioning)
memories와 memory_details를 1:1 관계로 분리하여 데이터 조회 효율을 높였습니다.

I/O 비용 절감: 지도 마커나 목록 렌더링 시에는 가벼운 메타데이터(memories)만 조회하고, 상세 내용 및 임베딩 값(memory_details)은 필요 시에만 로드합니다.

검색 최적화: 고중량 데이터(Vector, Text)를 분리 관리하여 인덱스 크기를 줄이고 전체적인 스캔 성능을 개선했습니다.

3. 타입 안정성 강화 (Enum Types)
mood, weather 필드에 문자열 대신 PostgreSQL Enum 타입을 도입했습니다.

데이터 무결성: DB 레벨에서 사전에 정의된 값만 허용하여 잘못된 데이터(오타 등) 유입을 원천 차단합니다.

비즈니스 로직 동기화: 프론트엔드 UI 선택지와 백엔드 상태값을 1:1로 일치시켜 데이터 규격을 정형화했습니다.

4. 확장성 및 운영 안정성 (Scalability)
Vector 관리 유연성: AI 모델 변경으로 임베딩 차원이 변하더라도 메인 테이블(memories) 구조 변경 없이 대응 가능합니다.

참조 무결성 정책: 삭제 시 cascade(연쇄 삭제)와 restrict(삭제 제한) 정책을 명확히 구분하여 데이터 유실 및 고립 데이터 발생을 방지합니다.

<img width="1119" height="692" alt="image" src="https://github.com/user-attachments/assets/ba79d67d-23aa-49c2-b5af-994091eb611d" />



