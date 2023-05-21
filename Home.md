![pexels-helena-lopes-693267](https://user-images.githubusercontent.com/121320706/236659196-d2ccf009-57af-45c8-aca4-66e781785c55.jpg)

1. <a href="#what">미니 프로젝트 주제</a>
1. <a href="#purpose">왜 이 주제였나?</a>
1. <a href="#funtion">어떠한 기능이 있나?</a>
1. <a href="#roles">역할 분담은?</a>
1. <a href="#how">어떻게 구현했나?</a>

<a name="what" />

## 미니 프로젝트 주제

서울 맛집(음식점)을 찾아주는 프로그램이다.

#### 한줄 소개

서울에 있는 맛집을 널리 알리고, 후기를 남기고, 검색해보세요. 한식, 양식, 중식, 일식 다양한 맛집을 찾아보고 추천받을 수 있습니다.


<a name="purpose" />

## 왜 이 주제였나?

서울의 주요 구인 영등포, 동작, 관악, 서초, 강남, 송파, 마포, 용산, 중구, 종로의 맛집을 손쉽게 찾아보고싶었습니다. 간단한 CRUD이지만 여러 장소의 실제 맛집을 데이터 수집을 통해 찾아볼 수 있는 장점이 있습니다.

<a name="funtion" />

## 어떠한 기능이 있나?

기본적인 기능인 __CRUD__ 부터 파일 I/O, 검색기능에 더해 별점 후기 기능까지

>맛집 등록, 불러오기, 수정, 삭제 기능
>종류와 구 단위로 맛집 검색 및 소개
>맛집 후기 작성 및 후기 보기
>파일 불러오기, 저장 기능

***

__1.맛집 등록, 불러오기, 수정, 삭제 기능__

<img width="367" alt="메뉴1" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/cb40e4bf-9f44-437d-acc2-f004a3123589">
<img width="679" alt="메뉴1결과" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/332373bc-7d9d-4e7f-814c-513b401f5731">
<img width="343" alt="메뉴3" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/fcc9717c-7168-43b0-970d-c07d1b015ff8">
<img width="617" alt="메뉴3결과" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/5e8c28ab-0421-4b85-a5bc-2296838e0b69">
<img width="291" alt="메뉴4" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/e3d21acd-9aea-424e-8fd9-09d013042734">
<img width="595" alt="메뉴4결과" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/baed1bbb-3b7b-415d-a4c0-0496177c7ff9">

__2.종류와 구 단위로 맛집 검색 및 소개__

<img width="600" alt="메뉴9" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/29b0a648-8c4f-4650-b0ad-43dfbad91d50">
<img width="697" alt="메뉴10" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/f2778977-9427-488a-ab6b-c40f4a5a0a70">
<img width="595" alt="메뉴11" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/bc78fc37-1876-4c1f-93b6-8a35e0f71580">

__3.후기 작성 및 후기 보기__

<img width="401" alt="메뉴7,8" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/7debb197-9158-4df1-ba38-a21a8a261b0d">

__4.파일 불러오기, 저장 기능__

<img width="628" alt="메뉴5" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/1dfaf539-8cca-4e76-930b-4374cbe53f12">
<img width="317" alt="메뉴6" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/9df19d85-e8b2-4778-be60-eecaac3b1f6d">
<img width="457" alt="메뉴6결과" src="https://github.com/YEEUNco/OSS_team-project/assets/128612418/a65e3fc8-291e-403c-aa7d-d2a1b2605e23">

<a name="roles" />

## 역할 분담은?

이예은
* CRUD
* 검색기능
* 데이터 수집 및 오류 수정

임혜원
* 파일 I/O
* Wiki
* 데이터 수집 및 오류 수정

<a name="how" />

## 어떻게 구현했나?

개발환경 및 언어
`C++` `git` `vscode`

이슈와 커밋으로 대화하였고 linkedlist를 활용하여 구현하였다.

맛집을 알고싶다면 저희의 코드를 실행시켜보세요!