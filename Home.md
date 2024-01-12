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

*Controller의 jsp 경로 : WEB-INF -> view -> 이름을 동일하게 설정하여 찾아감
 application.properties 의 아래 경로 이용함
  # JSP 경로 설정(경로 없으면 만들어줘야 함)
  spring.mvc.view.prefix=/WEB-INF/view/
  spring.mvc.view.suffix=.jsp

package com.rubypaper.view;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

import com.rubypaper.board.BoardServiceImpl;

@Controller
public class BoardController {
	@Autowired
        //부트는 Impl로 주입해야 함
	private BoardServiceImpl service;

	@GetMapping("getBoardList.do")
	String getBoardList(Model model) {
		System.out.println("=====> Controller getBoardList : ...");
		model.addAttribute("li", service.getBoardList());
		//WEB-INF - view - 밑에 동일한 이름으로 찾음
                //return을 .do로 가고자 하는 경우 redirect:으로 해야 함
		return "getBoardList";
	}
}

만약, Dao, Service, jsp추가 해서 안될 경우 pom.xml 다시 붙여넣기 함
[  pom.xml ]

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>3.2.1</version>
		<relativePath/> <!-- lookup parent from repository -->
	</parent>
	<groupId>com.rubypaper</groupId>
	<artifactId>Jungbo</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>war</packaging>
	<name>Jungbo</name>
	<description>Demo project for Spring Boot</description>
	<properties>
		<java.version>17</java.version>
	</properties>
		
	 <repositories>
	   <repository>
	   <id>public</id>
	   <url>https://repo1.maven.org/maven2/</url>
	   </repository>
	  </repositories>
		
	<dependencies>
		
	<!-- https://mvnrepository.com/artifact/com.oracle.database.jdbc/ojdbc8 -->
	<dependency>
	    <groupId>com.oracle.database.jdbc</groupId>
	    <artifactId>ojdbc8</artifactId>
	</dependency>	
				
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		
		<dependency>
			<groupId>org.mybatis.spring.boot</groupId>
			<artifactId>mybatis-spring-boot-starter</artifactId>
			<version>3.0.3</version>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
			<optional>true</optional>
		</dependency>
				
		<dependency>
			<groupId>org.projectlombok</groupId>
			<artifactId>lombok</artifactId>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-tomcat</artifactId>
			<scope>provided</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.mybatis.spring.boot</groupId>
			<artifactId>mybatis-spring-boot-starter-test</artifactId>
			<version>3.0.3</version>
			<scope>test</scope>
		</dependency>

	 <dependency>
       <groupId>org.apache.tomcat.embed</groupId>
       <artifactId>tomcat-embed-jasper</artifactId>
       <scope>provided</scope>
       </dependency>
       <!-- https://mvnrepository.com/artifact/jakarta.servlet/jakarta.servlet-api -->
      <dependency>
          <groupId>jakarta.servlet</groupId>
          <artifactId>jakarta.servlet-api</artifactId>
          <scope>provided</scope>
      </dependency>
      <!-- https://mvnrepository.com/artifact/jakarta.servlet.jsp.jstl/jakarta.servlet.jsp.jstl-api -->
      <dependency>
          <groupId>jakarta.servlet.jsp.jstl</groupId>
          <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
      </dependency>
      <!-- https://mvnrepository.com/artifact/org.glassfish.web/jakarta.servlet.jsp.jstl -->
      <dependency>
          <groupId>org.glassfish.web</groupId>
          <artifactId>jakarta.servlet.jsp.jstl</artifactId>
      </dependency>
		
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
				<configuration>
					<excludes>
						<exclude>
							<groupId>org.projectlombok</groupId>
							<artifactId>lombok</artifactId>
						</exclude>
					</excludes>
				</configuration>
			</plugin>
		</plugins>
	</build>

</project>


*src/main/resources
 static 폴더에 하위 경로로 이미지(img) 폴더를 만들어 지정한다.