# 로그인 문제 해결 가이드

## 🔍 증상별 분류

### 1. 로그인 화면이 로드되지 않음
**증상:**
- 로그인 페이지 접속 시 백지 화면
- "ERR_CONNECTION_TIMED_OUT" 오류

**원인:**
- 네트워크 문제
- Salesforce 서비스 장애
- 방화벽/프록시 차단

**해결 방법:**
1. [Salesforce Status](https://status.salesforce.com/) 확인
2. 사용자 네트워크 상태 확인
3. VPN 연결 확인 (해당 시)
4. 브라우저 캐시 삭제 시도

**관련 이슈:**
- #123 - 2024-01-15

---

### 2. 비밀번호 오류
**증상:**
- "Invalid username or password" 메시지

**원인:**
- 비밀번호 만료
- 계정 잠김 (5회 실패 시)
- Caps Lock 활성화

**해결 방법:**
1. Salesforce Setup → Users → [사용자명] 확인
2. 계정 상태 확인 (Active/Locked)
3. 필요 시 비밀번호 재설정:
```
   Setup → Users → [사용자] → Reset Password
```
4. 계정 잠김 해제:
```
   Setup → Users → [사용자] → Unlock
```

**예방:**
- 비밀번호 정책 안내 필요
- 만료 90일 전 알림 설정

---

### 3. MFA(다중 인증) 문제
**증상:**
- 인증 코드를 받지 못함
- "Verification code incorrect" 오류

**해결 방법:**
1. Salesforce Authenticator 앱 재동기화
2. 임시 인증 코드 생성:
```
   Setup → Users → [사용자] → Generate Temporary Verification Code
```
3. MFA 재설정 (마지막 수단)

**참고 자료:**
- [Salesforce MFA 공식 문서](링크)