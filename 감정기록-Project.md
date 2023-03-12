# 감정기록 Project :heart_eyes:

: Frontend-Developer 404 
>
: Commit상세 내역 및 Code관련 기록 예정 

***

## Introduce 

- 감정을 기록 하고
- 기록 한 감정을 List 로 보여주고
- 기록 한 감정을 Click 시 해당하는 감정기록 상세페이지로 이동하고
- 작성 된 날짜 순으로 filter , 감정점수에 따라 filter 가능하고
- 기록 된 감정을 수정 할 수 있는 나만의 감정기록Diary

## Project 기초 Setting

### [useReducer] 
#### - useReducer 선언 및 dispatch 설정 
![project_1](https://user-images.githubusercontent.com/84135850/224527306-f0bd64e9-5838-4b52-a6cb-124b88f64628.JPG)
#### - reducer 함수 생성
![project_2](https://user-images.githubusercontent.com/84135850/224527218-261e9350-38b9-4971-bc67-194654597ecf.JPG)

### [useContext] -  Context를 생성하고 Provider로 공급
![project_3](https://user-images.githubusercontent.com/84135850/224527354-e14bb997-f8db-4fdf-94bd-5e8d05e48aff.JPG)

## Project 공통 Component 

### [MyButton] 

![MyButton](https://user-images.githubusercontent.com/84135850/224479225-75fec416-7550-48bc-b418-862cc43d9a9f.JPG)

- Button을 생성하는 Component로 text,type,onClick을 인자값으로 받아 Button을 그린다.
- type에 따라서 Button의 css가 다르게 표시된다. 
- 기존 명시 된 css 와는 다른 이름으로 type이 들어오게 될 시 default값을 넣어주도록 설정

### [MyHeader]
![MyHeader](https://user-images.githubusercontent.com/84135850/224479388-6d3bacab-6506-49e8-addf-31c1b574843d.JPG)

- Header를 생성하는 Component leftChild, headText, rightChild 인자값으로 받아 Header를 그린다.


