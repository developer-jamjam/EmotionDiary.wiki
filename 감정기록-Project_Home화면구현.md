# 2023_03_07 ~ 2023_03_08 : Home화면 구현

## 1. Header 구현
![Home_header](https://user-images.githubusercontent.com/84135850/224479898-6698eed9-82d9-440e-965e-08dd6d83cf6c.JPG)
- MyHeader Component import
  - [headText]
    - 현재 시점을 표시한다. 
    - [curDate, setCurDate] = useState(new Data()) 사용 기본값을 현재 날짜로 Setting
    - headText = `${curDate.getFullYear()}년 ${curDate.getMonth()+1}월 `
 
  - [leftChild, rightChild]
     - 왼쪽 버튼 , 오른쪽 버튼을 구현 한다.
     - leftChild , rightChild에 각각 MyButton컴포넌트를 Setting한다.
     - rightChild Button onClick에 increaseMonth함수 전달 (Month를 한달 앞으로 이동)
     - leftChild Button onClick에 decreaseMonth함수 전달  (Month를 한달 뒤로 이동)
      ![home_header_func](https://user-images.githubusercontent.com/84135850/224480045-a8a95e98-acff-4851-a4fa-974394f0b84e.JPG)

## 2. List 구현 (dummyData생성) 
- [dummyData] - **App.js**
  - {id , emotion, content, date } 값을 넣은 dummyData를 생성 
  - dummyData를 data 기초 값으로 넣어준다. 
- [dummyData] - **Home.js**
  - useContext() 활용하여 data를 공급 받는다. 
  - 상단의 header Button에 따라 Month가 이동하고 그에 따라 data가 해당 Month에 맞게 표시될 수 있게 하기위해 useEffect() 사용

  ![Home_useEffect](https://user-images.githubusercontent.com/84135850/224523683-c71b5e8f-239f-466d-a678-644b2a1b4f64.JPG)
  - if 사용이유 => 시간이 소요되는 작업이므로 diaryList가 비어있을시엔 동작하지 않도록 구현 
- [List]
- components 폴더에 DiaryList.js 생성 

   ![diaryList_filter](https://user-images.githubusercontent.com/84135850/224525349-a6079285-8e1e-4439-b68c-c4e47e723dd7.JPG)
  - [ControlMenu ] 
    - list 상단의 filter 구현을 위한 ControlMenu Component 생성 
    - ControlMenu Component {value, onChange, optionsList}를 인자로 받는다. 
    ![diaryList_controlMenu](https://user-images.githubusercontent.com/84135850/224524549-7d74e045-61ad-423d-9f83-852fb293d93d.JPG)

  - [getProcessedDiaryList()]
    - ControlMemu Component를 통해 구현 된 filter가 동작할 수 있도록 하기 위한 함수
    - 원본 배열을 건드리지 않도록 배열을 Copy 깊은 복사 사용 ``` JSON.parse(JSON.stringify(diaryList)); ```
    - 객체로 이루어진 배열을 정렬하기 위한 비교함수를 생성 
     ![diaryList_getProcessed](https://user-images.githubusercontent.com/84135850/224525234-1a649726-0f42-4f7d-91f4-e4fd59946e99.JPG)

  - [Button]
    - 새로운 감정기록을 작성할 수 있게 이동해주는 Button 
    - MyButton import { type : "positive" , text : "새로운 감정기록하기" , onClick: ``` {()=> navigate("/new")``` }
    - useNavigate 사용하여 페이지 이동 
      

  - [DiaryItem]

       ![diaryList_item](https://user-images.githubusercontent.com/84135850/224525723-e1e1d0cb-05a0-4c94-92b9-e4b1ed8cf7ef.JPG)

    - components 폴더에 DiaryItem.js 생성 
    - {id,emotion,content,date}을 인자로 받는다. 
    - 감정에 따라서 동적으로 className 지정 
    - DiaryItem의 제목 or img Click 시 상세 페이지로 이동 , 기록수정 button Click 시 수정페이지로 이동 할 수 있도록 하기 위해 useNavigate 사용
    
 

 
    