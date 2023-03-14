# 2023_03_08 : Diary 화면 구현 (상세화면)
  - Edit.js 에서 했던 것과 동일하게 useParams()로 path variable로 id를 가져오고,
  - useContext() 사용 DiaryStateContext에서 공급하는 값을 diaryList라는 변수에 넣어주고
  - useEffect()사용하여 useParams()로 받은 id 의 값과 일치하는 data를 diaryList에서 찾아오도록 구현
  ```js
   useEffect(()=> {
     if (diaryList.length >= 1) { 
       const targetDiary = diaryList.find((it)=> parseInt(it.id) === parseInt(id));
     }
     if (targetDiary) { // 감정기록이 존재할 때 useState() 사용하여 받아온 값을 넣어준다. const [data, setData] = useState();
       setData(targetDiary);
     } else { // 감정기록이 없을때 
       // alert 을 띄우고  useNavigate()사용하여 Home로 보내주도록 구현, 뒤로가기 해도 잘못된 id값이 넘어온 페이지로는 다시 갈 수 없게 구현  
       alert("감정기록이 없습니다.")
       navigate('/',{ replace: true}); 
     }
   },[id,diaryList] )
  ```
  ```js
    if (!data) { //data의 값이 없을때
       return <div className="DiaryPage">로딩중입니다 .... </div>
    } else { //data의 값이 있을때 render하도록 구현
      .....
    }
  ```
### 1. Header 구현
  ![diary_header](https://user-images.githubusercontent.com/84135850/225008331-08054624-25d6-46c1-87ec-96dd9e924a0f.JPG)
  - `<MyHeader />` import 
  ```js
    <MyHeader 
      headText={`${getStringDate(new Date(data.date))} 감정기록`} // 날짜를 받아 yyyy-mm-dd형식으로 반환해주는 getStringDate()사용
      leftChild={<MyButton text={"◀ 뒤로가기"} onClick={()=> navigate(-1)} />} //useNavigate()사용 
      rightChild={<MyButton text={"기록수정"} onClick={()=>navigate(`/edit/${data.id}`)} />} //useNavigate()사용 
    />
  ```

### 2. Emotion 구현
  ![diary_emotion](https://user-images.githubusercontent.com/84135850/225008340-44b3e703-944b-4841-a778-ee1e7e08d8ce.JPG)
  - DiaryEditor.js 에서 만든 emotionList를 사용 ( DiaryEditor.js에 있는 emotionList 중복코드 방지를 위해 util에 따로 js파일을 생성 후 코드이동)
    - 중복코드 방지를 위해 util폴더에 js파일 생성 코드이동 후 export 시킨 뒤 필요한 곳에서 import 할 수 있게 하는 것 (getStringDate()도 같은원리)
  ```js
   const curEmotionData = emotionList.find((it)=>parseInt(it.emotion_id) === parseInt(data.emotion));
   // emotionList import하여 find()사용 data.emotion의 값과 emotion_id의 값이 일치하는 data를 curEmotionData에 넣어준다.
  ``` 
  - `curEmotionData.emotion_img` `curEmotionData.emotion_descript` 값으로 화면 구현

### 3. Content 구현
  ![diary_content](https://user-images.githubusercontent.com/84135850/225008337-a2c1b76b-13e7-412d-a1b1-8c1008916765.JPG)
  - useEffect()사용하여 setData로 넣은 data의 data.content 값을 넣어 화면 구현
