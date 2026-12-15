# SpringBootInternals

Spring Boot의 **자동 구성이 안에서 어떻게 동작하는지** 소스 코드를 따라가며 정리한 노트입니다.
`SpringApplication.run()`에서 출발해 `refresh()`, `ConfigurationClassPostProcessor`, `@EnableAutoConfiguration`과 `AutoConfigurationImportSelector`, `AutoConfiguration.imports`까지 이어지는 흐름을 순서대로 따라갑니다.

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=white)
![Spring Framework](https://img.shields.io/badge/Spring%20Framework-6DB33F?logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)

> 2025년 7월에 정리했습니다. Spring Security의 권한 검사와 JWT 운용 노트도 함께 들어 있습니다.

<br>

## 목차

- [한눈에 보기](#한눈에-보기)
- [읽는 순서](#읽는-순서)

<br>

## 한눈에 보기

<p align="center">
  <img src="docs/images/overview.png" alt="자동 구성 흐름: SpringApplication.run() → refresh() → ConfigurationClassPostProcessor → @EnableAutoConfiguration → BeanDefinition 등록 → 빈 생성, 그리고 Security · JWT" width="100%">
</p>

<br>

## 읽는 순서

### 1. 부트스트랩: 애플리케이션이 뜨기까지

- [Spring Boot 소개](<1. Spring Boot Intro.md>)
- [Spring Boot의 부트스트랩 구조](<2. Spring Boot의 부트스트랩 구조.md>)
  - [SpringApplication.run()](<2.1 SpringApplication.md>)
  - [refresh()의 전체 라이프사이클](<2.2 refresh.md>)
  - [spring-boot-starter.jar](<2.3 spring-boot-starter.jar.md>)
  - [spring-boot-autoconfigure.jar](<2.4 spring-boot-autoconfigure.jar.md>)

### 2. 자동 구성: 설정 클래스가 어떻게 골라지는가

- [@EnableAutoConfiguration](<3. @EnableAutoConfiguration.md>): `AutoConfigurationImportSelector`, `DeferredImportSelector`
- [@EnableAutoConfiguration의 내부 동작 분석](<19. @EnableAutoConfiguration의 내부 동작 분석.md>)
- [ConfigurationClassPostProcessor](<4. ConfigurationClassPostProcessor.md>): `@Configuration` 클래스를 처리하는 주체
- [BeanDefinitionRegistryPostProcessor와 ImportBeanDefinitionRegistrar](<5. BeanDefinitionRegistryPostProcessor and ImportBeanDefinitionRegistrar.md>)
- [@Import와 @ImportResource](<6. Import and ImportResource.md>)
- [spring.factories](<7.  spring.factories.md>)
- [SpringFactoriesLoader](<8. SpringFactoriesLoader.md>)
- [AutoConfiguration.imports](<14. AutoConfiguration.imports.md>): Spring Boot 3.x의 자동 구성 등록 방식
- [@AutoConfiguration vs @Configuration](<13. @AutoConfiguration vs @Configuration.md>)
- [@EnableXxx 애노테이션의 내부 구현](<18. @EnableXxx.md>)
- [spring-boot-starter](<21. spring-boot-starter.md>)

### 3. 조건부 구성

- [@Conditional](<15. @Conditional.md>)
- [@ConditionalOnClass vs @ConditionalOnBean](<16. @ConditionalOnClass vs @ConditionalOnBean.md>)

### 4. 빈 정의와 컴포넌트 스캔

- [@ComponentScan의 내부 처리 흐름](<9. @ComponentScan.md>)
- [@ComponentScan과 ClassPathBeanDefinitionScanner](<11. @ComponentScan.md>)
- [@Import vs @ComponentScan](<17. @Import vs @ComponentScan.md>)
- [BeanDefinition](<10. BeanDefinition.md>)
- [BeanDefinition과 MergedBeanDefinitionPostProcessor](<12. BeanDefinition.md>)
- [BeanDefinition과 BeanPostProcessor의 협업 구조](<20. BeanDefinition과 BeanPostProcessor의 협업 구조.md>)

### 5. Spring Security와 인증

- [인증 방식 비교](<web_authentication.md>)
- [RFC 7235: 401 응답과 WWW-Authenticate](<RFC-7235.md>)
- [Bearer Token](<security/Bearer Token.md>)
- 권한 검사: [hasAuthority / hasAnyAuthority / hasRole / hasAnyRole](<security/hasAuthority hasAnyAuthority hasRole hasAnyRole.md>) · [hasAuthority vs hasAnyAuthority](<security/hasAuthority vs hasAnyAuthority.md>) · [hasRole vs hasAnyRole](<security/hasRole() vs hasAnyRole().md>) · [access()](<security/access.md>)
- JWT: [서명](<security/jwt signature.md>) · [서명 알고리즘](<security/Signature Algorithm.md>) · [HMAC-SHA](<security/HMAC-SHA.md>) · [Refresh Token](<security/jwt refreshtoken.md>) · [Blacklist](<security/jwt blacklist.md>)
- 예제: [Security 설정 예제](<security/sample.md>) · [메서드 보안 예제](<security/methodsecurity sample.md>)

### 그 밖의 글

- [MAVEN2_CLASSPATH_CONTAINER](<MAVEN2_CLASSPATH_CONTAINER.md>): Eclipse에서 Maven 의존성이 클래스패스에 잡히는 방식
