*SPRING BOOT 다운로드URL 
-> https://spring.io/tools/

*jar와 war
 Spring는 war로 무조건 배포였지만,
 Spring boot은 jar과 war도 가능함
 war 는 파일다운로드 기능이 있어야 하는 기능이 있는 경우 jar사용 불가

*프로젝트 만들기
Type : Gradle(문장으로 설정), Maven(pom.xml)
Packaging : war
Create new Spring Starter Project
Group과 package 이름 동일
일단 Java version : 17

Developer Tools : Lombok, Spring Boot DevTools, Mybatis, Oracle Driver, Spring Web

*Package Explorer
 /src/main/resources
       /application.properties

*application.properties
spring.main.web-application-type=servlet
server.port=8888

여기까지만 하면  oracle과 mybatis관련 사항이 없다고 톰캣 오류 남.

그래서 추가 설정
spring.main.web-application-type=servlet
server.port=8888

# 오라클 컨넥션 정보
spring.datasource.driver-class-name=oracle.jdbc.driver.OracleDriver
spring.datasource.url =jdbc:oracle:thin:@localhost:1521:xe
spring.datasource.username=system
spring.datasource.password=1234

# JSP 경로 설정(경로 없으면 만들어줘야 함)
spring.mvc.view.prefix=/WEB-INF/view/
spring.mvc.view.suffix=.jsp

#thymeleaf cache setting
#spring.thymeleaf.cache=false


####  다중 mapper 설정하기
mybatis.mapper-locations=classpath:mappers/**/*.xml


# 자료실 설정
spring.servlet.multipart.enabled=true
spring.servlet.multipart.max-file-size=20MB

*pom.xml dependencies 바로 위에 추가
	<!-- JSTL 의존성 추가 (1)  -->
	    <dependency>
	       <groupId>javax.servlet</groupId>
	       <artifactId>jstl</artifactId>
	       <version>1.2</version>
	    </dependency>
	    
	    <!-- JSP 컴파일을 위한 라이브러리 추가  (2) -->
	    <dependency>
	       <groupId>org.apache.tomcat.embed</groupId>
	       <artifactId>tomcat-embed-jasper</artifactId>
	    </dependency>

*application.properties 
 mybatis 기존 설정파일 대체
 mybatis.mapper-locations=classpath:mappers/**/*.xml

*Eclipse Marketplace
 Help - Eclipse Marketplace - Eclipse Enterprise Java and Web Developer 3.31 설치

*Mybatis의 xml 위치
 classpath(src/main/resources)의 mappers/board-mapper.xml (-> application.properties에서 지정됨)

*시작은 com.rubypaper -> JungboApplication.java 우측클릭 -> Run As -> Spring Boot App 실행

package com.rubypaper;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class JungboApplication {

	public static void main(String[] args) {
		SpringApplication.run(JungboApplication.class, args);
	}

}

*com.rubypaper.board 의 BoardDaoImpl.java 가 없어짐