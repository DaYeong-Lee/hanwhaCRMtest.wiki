# 권한 문제 해결 가이드

## 🔐 권한 구조 이해

### Salesforce 권한 계층
1. **Profile** - 기본 권한 세트
2. **Permission Set** - 추가 권한 부여
3. **Role** - 데이터 접근 범위
4. **Sharing Rules** - 레코드 공유 규칙

---

## 🔍 증상별 해결

### 1. 특정 객체 접근 불가
**증상:**
- "Insufficient Privileges" 오류
- 메뉴에 특정 탭이 보이지 않음

**진단 절차:**
1. Setup → Users → [사용자] → Profile 확인
2. Object Settings에서 해당 객체 권한 확인:
   - Read
   - Create
   - Edit
   - Delete
   - View All
   - Modify All

**해결 방법:**
- **옵션 A:** Profile 수정 (같은 Profile 사용자 모두 영향)
- **옵션 B:** Permission Set 할당 (개별 사용자)
```
  Setup → Permission Sets → [권한 세트] → Manage Assignments
```

**체크리스트:**
- [ ] Profile의 객체 권한 확인
- [ ] Field Level Security 확인
- [ ] Page Layout 할당 확인

---

### 2. 특정 레코드 접근 불가
**증상:**
- 일부 레코드만 보임
- "You don't have access to this record" 오류

**원인:**
- Role Hierarchy
- Sharing Rules
- Manual Sharing
- Owner 기반 접근

**진단 방법:**
1. 레코드 상세 → Sharing 버튼 클릭
2. "Why can't I see this record?" 분석 도구 사용

**해결 방법:**
1. Role 확인 및 조정
2. Sharing Rule 생성/수정
3. Manual Sharing 추가:
```
   레코드 → Sharing → Add
```

---

### 3. 보고서/대시보드 접근 불가
**증상:**
- 보고서 폴더가 보이지 않음
- "Insufficient Privileges to view this report"

**해결 방법:**
1. 폴더 공유 설정 확인:
```
   Reports → [폴더] → Share → Add Users/Groups
```
2. 필요 권한:
   - View Reports in Public Folders (Profile)
   - Run Reports (Permission Set)

---

## 📋 권한 요청 템플릿

### 일반 권한 요청
```
요청자: 
요청일: 
필요 권한: 
사용 목적: 
승인자: 
처리 날짜: 
처리 내역: 
```

### 권한 변경 로그
| 날짜 | 사용자 | 변경 내용 | 승인자 | 비고 |
|------|--------|-----------|--------|------|
| 2024-01-15 | 홍길동 | Account Edit 권한 추가 | 김팀장 | 영업팀 이동 |