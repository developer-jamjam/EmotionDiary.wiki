# 2023_03_08 : New 화면 구현 & Edit 화면 구현
 
### New화면과 Edit 화면은 거의 동일 Components 폴더에 DiaryEditor.js 생성 후 import 하도록 구현 
## [DiaryEditor.js] 
### 1. Header 구현 
![new_page_h](https://user-images.githubusercontent.com/84135850/224527809-6255d610-2a42-40e5-893c-3fe16eb7fd32.JPG)
![edit_h](https://user-images.githubusercontent.com/84135850/224528076-7f77f77d-3726-4a89-a829-48d5da41cc91.JPG)

- [MyHeader] 
  - headText : ``` headText={isEdit ? "감정 수정하기" :"감정 기록하기"} ```
  - leftChild : ``` {<MyButton text={"◀ 뒤로가기"} onClick={()=> navigate(-1)}/>} ```

### 2. Content 구현 (useState 사용) 
![new_page_d](https://user-images.githubusercontent.com/84135850/224527806-8fb2c46f-531b-490f-9f84-d7496b08af84.JPG)

- [Date Select]
  - **New 화면**
    - useState 사용하여 값 Setting 및 Change 할 수 있도록 구현 , 화면 진입시 현재날짜 Setting 되어 표시되도록 구현 
    ```js
      const [date, setDate] = useState(getStringDate(new Date()));
      //날짜Date를 받아 yyyy-mm-dd 형식으로 반환해주는 함수 getStringDate import하여 값을 Setting
    ```
  - **Edit 화면**
    - 수정Button을 누른 날짜로 Setting 되어 표시 되도록 구현 
  - ``` <input className="input_date" type="date" value={date} onChange={(e)=>setDate(e.target.value)} /> ```

![new_page_e](https://user-images.githubusercontent.com/84135850/224527808-76242f9a-4c0e-48a1-b1c9-c5376489b9f9.JPG)
- [Emotion Select] 
  - **New 화면**
    - 화면 load 시 default Emotion 3번으로 Setting 되어 표시 
  - **Edit 화면**
    - 화면 load 시 수정 할 데이터에 Setting된 Emotion 으로 표시 
  - emotionList 생성 {emotion_id, emotion_img, emotion_descript }
  - EmotionItem.js 생성 
    - [EmotionItem.js] - { emotion_id , emotion_img , emotion_descript , onClick, isSelected } 인자 값으로 받아 화면을 그린다. 
    - onClick => handleClickEmote함수 구현 (emotion값을 받아 SetEmotion 하는 함수) 

![new_page_c](https://user-images.githubusercontent.com/84135850/224527805-1d6c53e0-e5d7-4920-b4bc-23c498f630f9.JPG)
    
- [Content] 
  - **New 화면**
    - 화면 load 시 placeHolder 값 표시 , content 입력 시 사라진다.  
  - **Edit 화면**
    - 화면 load 시 수정 할 데이터에 Setting된 content 표시 

## 3. 하단 Button 구현 

![new_page_b](https://user-images.githubusercontent.com/84135850/224527810-57b0f385-acab-4fdd-8510-80fdd8875d03.JPG)

  - [기록취소]
    - useNavigate() 사용하여 한 단계 뒤로 가도록 구현 
  - [기록완료]
    - button type="positive" 
    - onClick 함수 구현 handleSubmit 
      - useRef() 사용 content에 내용이 입력되지 않은 상태로 Click 시 content에 focus되도록 구현 
      - useContext() 사용 DiaryDispatchContext에서 Provider로 공급하는 onCreate , onEdit 을 받아와 window.confirm 값이 true 일때와 false일때의 동작을 구현
      - window.confirm값이 true =>  **New 화면** : ``` onCreate(date, content, emotion); ```  **Edit화면** : ```onEdit(originData.id, date, content, emotion);```
      - onCreate or onEdit 이후 Home화면으로 돌아가도록 구현 useNavigete()사용 , ``` { replace:true } ```  옵션을 주어 뒤로가기 했을때 다시 해당 Page로 진입하지 못하도록 구현  

## [New.js]
   ![new_js](https://user-images.githubusercontent.com/84135850/224993772-6b496072-cd7c-4e48-b6e0-97739fa24eab.JPG)
  - DiaryEditor.js Import해준다. 

## [Edit.js]
  - path variable을 받을 수 있게 App.js 에서 설정 해준다. `<Route path='/edit/:id' element={<Edit />} />`
  - path variable을 Edit.js 에서 받아와 사용할 수 있게 useParams()사용 **Edit.js**  `const {id} = useParams();`
  - useContext() 사용 DiaryStateContext에서 공급하는 값을 diaryList라는 변수에 넣어준다.
  - useEffect()사용하여 useParams()로 받은 id 의 값과 일치하는 data를 diaryList에서 찾아오도록 구현

  ```js
   useEffect(()=> {
     if (diaryList.length >= 1) { 
       const targetDiary = diaryList.find((it)=> parseInt(it.id) === parseInt(id));
     }
     if (targetDiary) { // useState() 사용하여 받아온 값을 넣어준다. const [originData, setOriginData] = useState();
       setOriginData(targetDiary);
     } else { // id가 잘못 전달 되었을 때 useNavigate()사용하여 Home로 보내주도록 구현, 뒤로가기 해도 잘못된 id값이 넘어온 페이지로는 다시 갈 수 없게 구현  
       navigate('/',{ replace: true}); 
     }
   },[id,diaryList] )
  ```
  - originData에 값이 있을때만 DiaryEditor를 render하도록 구현 하며 Prop으로 isEdit과 originData를 전달 해준다. 
  - ` {originData && <DiaryEditor isEdit={true} originData={originData} />} `
![edit_js](https://user-images.githubusercontent.com/84135850/225004711-355d9462-7a04-4df9-96db-e8b3fdd2c341.JPG)

