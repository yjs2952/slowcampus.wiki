*****************************************************************

* 이 저장소는 10월 26일부터 11월 12일까지 진행 된 Spring 기초 게시판 만들기 프로젝트를 정리한 문서입니다.

*****************************************************************
## 목차 (Table of Contents)

* [프로젝트 개요 (Overview)](#)
* [IntelliJ 기반 Spring 기본 프로젝트 설정](#)
* [DTO 작성](#)
* [DAO 작성](#)
* [Service 작성](#)
* [Controller 작성](#)

## 프로젝트 개요

## IntelliJ 기반 Spring 기본 프로젝트 설정
* 필수 도구 : IntelliJ IDEA (Community or Ultimate Edition)

### 프로젝트 생성
#### Maven 프로젝트 생성

#### pom.xml을 통한 library 다운로드
* Spring및 JSP
'''
<packaging>war</packaging>
'''

dependency는 아래와 같이 추가한다. 
'''java
	<dependencies>
		<!-- Spring -->
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>${spring.version}</version>
		</dependency>


		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-webmvc</artifactId>
			<version>${spring.version}</version>
		</dependency>

		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-test</artifactId>
			<version>${spring.version}</version>
		</dependency>

		<!-- Servlet JSP JSTL -->
		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>javax.servlet-api</artifactId>
			<version>3.1.0</version>
			<scope>provided</scope>
		</dependency>

		<dependency>
			<groupId>javax.servlet.jsp</groupId>
			<artifactId>javax.servlet.jsp-api</artifactId>
			<version>2.3.1</version>
			<scope>provided</scope>
		</dependency>

		<!-- jsp는 결과를 출력 JSTL & EL(WAS에 있다.) -->
		<dependency>
			<groupId>jstl</groupId>
			<artifactId>jstl</artifactId>
			<version>1.2</version>
		</dependency>


		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>4.12</version>
			<scope>test</scope>
		</dependency>
        
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-jdbc</artifactId>
			<version>${spring.version}</version>
		</dependency>
	
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-tx</artifactId>
			<version>${spring.version}</version>
		</dependency>

		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>5.1.45</version>
		</dependency>

		<!-- basic data source -->
		<dependency>
			<groupId>org.apache.commons</groupId>
			<artifactId>commons-dbcp2</artifactId>
			<version>2.1.1</version>
		</dependency>

		<!-- Apache Commons FileUpload -->
		<dependency>
			<groupId>commons-fileupload</groupId>
			<artifactId>commons-fileupload</artifactId>
			<version>1.3.1</version>
		</dependency>

		<!-- Apache Commons IO -->
		<dependency>
			<groupId>commons-io</groupId>
			<artifactId>commons-io</artifactId>
			<version>2.4</version>
		</dependency>


	</dependencies>
'''

plugin은 java jdk 1.8과 tomcat plugin을 설정해준다.

'''
	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.6.1</version>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>

			<!-- maven에서 tomcat을 실행한다. -->
			<plugin>
				<groupId>org.apache.tomcat.maven</groupId>
				<artifactId>tomcat7-maven-plugin</artifactId>
				<version>2.1</version>
				<configuration>
					<charset>UTF-8</charset>
					<uriEncoding>UTF-8</uriEncoding>
					<port>8080</port>
					<path>/</path>
				</configuration>
			</plugin>
		</plugins>
	</build>
'''

### Spring 프로젝트 기본 설정
#### package 생성

#### config package의 필요 Class 생성
* **ApplicationConfig**
 * Java Config(@Configuration) 파일이다. DAO와 Service의 패키지의 Bean들을 ComponentScan 하여, Bean으로 생성한다.

* **DBConfig**

* **WebInitializer**

* **WebMvcContextConfiguration**


 * 참고 : Servlet 3.0 미만에서 사용하는 web.xml과의 비교