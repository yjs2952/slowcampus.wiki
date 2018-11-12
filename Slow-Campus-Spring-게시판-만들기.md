*****************************************************************

* 이 저장소는 10월 26일부터 11월 12일까지 진행 된 Spring 기초 게시판 만들기 프로젝트를 정리한 문서입니다.

*****************************************************************
## 목차 (Table of Contents)

* [프로젝트 개요 (Overview)](# 프로젝트 개요)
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

### Spring 프로젝트 기본 설정
#### package 생성

#### config package의 필요 Class 생성
* **ApplicationConfig**
 * Java Config(@Configuration) 파일이다. DAO와 Service의 패키지의 Bean들을 ComponentScan 하여, Bean으로 생성한다.

* **DBConfig**

* **WebInitializer**

* **WebMvcContextConfiguration**


 * 참고 : Servlet 3.0 미만에서 사용하는 web.xml과의 비교