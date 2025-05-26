## ERD
![image](https://github.com/user-attachments/assets/25b23ba3-d373-44e5-9ab3-24a5d1be48b4)

## Index
### `github_id`로 사용자 조회
```mysql
select id
from users
where github_id = :github_id;

select count(*) > 0
from users
where github_id = :github_id;
```
### Index
```mysql
create index idx_users_github_id
on users (github_id);
```

### Before
![image](https://github.com/user-attachments/assets/6f1f7751-f6f2-4619-9d05-1dd8cf546d27)
- `type : ALL`로 테이블 풀 스캔을 통한 비효율적 접근
- 실행 시간 42ms

### After
![image](https://github.com/user-attachments/assets/e3a901fc-8c49-4383-b92f-5e3bcd63fb51)
- `type : ref`로 인덱스를 사용한 등가 조건 검색
- `Extra`에 `Using index`포함, 커버링 인덱스를 사용 통해 디스크 접근 최소화
- 실행 시간 5ms, 약 88% 단축

### `github_repo_id`와 `notification_type`으로 알림 동의 내역 조회
```mysql
select *
from notification_agreements
where github_repo_id = :github_repo_id
  and notification_type = :notification_type;
```

### Index
```mysql
create unique index ux_notification_agreements_github_repo_id_notification_type
on notification_agreements (github_repo_id, notification_type);
```

### Before
![image](https://github.com/user-attachments/assets/2f9c4cac-c53f-4775-8f03-8557db7ea85c)
- `type : ALL`로 테이블 풀 스캔을 통한 비효율적 접근
- 실행시간 293ms

### After
![image](https://github.com/user-attachments/assets/49a8df13-4150-4be5-889e-15a61f848d54)
- `type : const` 쿼리 결과가 정확히 하나의 row로 결정, 복합 인덱스가 완전히 활용됨
- `Extra : Using where`없음. 인덱스로 모든 조건을 충족하여, 별도 필터링 불필요
- 실행시간 57ms, 약 80% 단축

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
