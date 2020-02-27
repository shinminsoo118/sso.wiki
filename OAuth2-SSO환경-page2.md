## 1. SSO 환경 구성을 위한 OAuth확장
OAuth를 사용해서 SSO를 구성하기 위해 인가 승인 유형 중 인가 코드 승인 방식을 사용하였고, OAuth가 기본으로 제공하는 2개의 Endpoint와 별도 구현한 2개의 Endpoint로 SSO서버를 구성하였습니다.
![](http://www.nextree.co.kr/content/images/2017/08/10.png)
위 SSO 환경에서의 로그인, SSO처리, 로그아웃 시나리오를 차례대로 살펴보겠습ㄴ디ㅏ.

### 1.1 로그인 시나리오
구성한 SSO 환경의 로그인 시나리오는 아래 그림과 같습니다.
![](http://www.nextree.co.kr/content/images/2017/08/11.png)
1. 각 시스템들은 인증되지 않은 사용자의 요청을 SSO서버로 리다이렉트 합니다.
2. 유효한 인증 이력이 없는 인증 요청에 대해 SSO 서버는 로그인 페이지로 응답합니다.
3. 유효한 로그인 정보로 로그인 요청을 받은 SSO서버는 이 요청을 시스템으로 리다이렉트(인가 코드포함)합니다.
4. 인가 코드를 포함한 요청을 받은 시스템은 SSO서버로부터 접근 토큰과 사용자 정보를 획득하여 해당 사용자의 로그인 처리를 한 후 원래 요청의 결과로 응답한다.

### 1.2 SSO 처리 시나리오
![](http://www.nextree.co.kr/content/images/2017/08/12.png)
1. 한 시스템을 통해 로그인한 사용자가 다른 시스템의 인증이 요구되는 페이지를 요청하면 해당 시스템은 이 요청을 SSO서버로 리다이렉트 합니다.
2. 유효한 인증 이력이 없는 요청에 대해 SSO서버는 이 요청을 시스템으로 리다이렉트(인가 코드포함)합니다.
3. 인가 코드를 포함한 요청을 받은 시스템은 SSO 서버로부터 접근 토큰과 사용자 정보를 획득하여 해당 사용자의 로그인 처리를 한 후 원래 요청의 결과로 요청한다.
### 1.3 로그아웃 시나리오
로그인한 사용자가 SSO환경에서 로그아웃시 처리 과정은 아래 그림과 같습니다.
![](http://www.nextree.co.kr/content/images/2017/08/13.png)
1. 로그인한 사용자가 한 시스템에게 로그아웃을 요청하면 시스템은 이 요청을 SSO서버의 로그아웃 페이지로 리다이렉트 합니다.
2. 로그아웃 요청을 받은 SSO서버는 해당 사용자로 로그인된 모든 시스템에게 로그아웃을 요청합니다.
### 2.1 프로젝트 구성
![](http://www.nextree.co.kr/content/images/2017/08/14.png)
- 메이븐 구성
```java

<project ......>
  ......
  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>1.5.2.RELEASE</version>
  </parent>

  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.security.oauth</groupId>
      <artifactId>spring-security-oauth2</artifactId>
    </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-jdbc</artifactId>
    </dependency>
    <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-data-jpa</artifactId>
      </dependency>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-thymeleaf</artifactId>
      </dependency>
      <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-devtools</artifactId>
      <optional>true</optional>
    </dependency>

    <dependency>
      <groupId>com.h2database</groupId>
      <artifactId>h2</artifactId>
      <scope>runtime</scope>
    </dependency>
    <dependency>
      <groupId>org.apache.httpcomponents</groupId>
      <artifactId>httpclient</artifactId>
    </dependency>

    <dependency>
      <groupId>org.webjars</groupId>
      <artifactId>jquery</artifactId>
      <version>3.2.0</version>
    </dependency>
    <dependency>
      <groupId>org.webjars</groupId>
      <artifactId>bootstrap</artifactId>
      <version>3.3.7</version>
    </dependency>
  </dependencies>
  ......
</project>
```

