## ERD
![image](https://github.com/user-attachments/assets/25b23ba3-d373-44e5-9ab3-24a5d1be48b4)

## DB 컨벤션
### 테이블명
- 소문자 + snake_case, ex) `user_accounts`
- 복수형 권장 - 엔티티 집합 의미, ex) `users`
- 접두사/접미사 지양 - 명확한 도메인으로 구분, ex) `app_users` ❌, `users` ✅

### 컬럼명
- 소문자 + snake_case, ex) `created_at`
- 테이블명 생략 - 중복 생략
- `boolean` 값은 `is`, `has`, `flag_` 로 시작, ex) `is_active`

### 기본키 및 외래키
- 기본키 `id` 사용
- 외래키 - 참조 테이블 + `_id` , ex) `orders.user_id`

### 날짜/시간 컬럼명
- 생성 시각 `created_at`
- 최종 수정 시각 `updated_at`
- 삭제 시각 `deleted_at`

### 인덱스, 제약 조건, 트리거 이름
- 인덱스 - `idx_<테이블명>_<컬럼명>` → `idx_users_email`
    - 복합 인덱스 - `idx_<테이블명>_<컬럼1>_<컬럼2>...` → `idx_users_email_password`
- 외래키 - `fk_<테이블명>_<참조테이블>` → `fk_orders_users`
- 유니크 제약 - `uk_<테이블명>_<컬럼명>` → `uk_users_email`
- 트리거 - `trg_<테이블명>_<이벤트>` → `trg_users_before_insert`

### 기타
- NULL 최소화 - 가능한 NOT NULL + 기본값 지정

## Index