# egovframe_keycloak

eGovFrame 기반의 간단한 Spring MVC 샘플 프로젝트에 Keycloak(Spring Security Adapter) 연동을 추가한 예제입니다.  
`/egovSampleList.do` 요청을 보호하고 Keycloak에서 발급된 인증 정보를 바탕으로 접근을 제어합니다.

**주요 구성**
- Java 8, Maven, WAR 패키징
- eGovFrame 실행환경(3.10.0), Spring Security(4.2.3)
- Keycloak Spring Security Adapter(18.0.2)
- View: JSP(`/WEB-INF/jsp/egovframework/example/sample/egovSampleList.jsp`)

**보안 흐름**
- Spring Security 필터 체인에 Keycloak 필터를 등록
- `context-security.xml`에서 `ROLE_super-admin` 권한을 요구

**Keycloak 설정 파일**
- 위치: `src/main/webapp/WEB-INF/keycloak.json`
- 필수 값: `auth-server-url`, `realm`, `resource` 등

**실행**
- 빌드: `mvn clean package`
- 배포: 생성된 WAR(`target/test-1.0.0.war`)를 Tomcat 등에 배포
- 진입: `/egovSampleList.do`

**참고**
- 현재 `keycloak.json`은 내부 개발 환경의 주소가 들어 있으므로 실제 환경에 맞게 수정해야 합니다.

---

- home path
- properties -> Web Project Settings - Context root
