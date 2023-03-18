# 2023_03_15 
### Edit.js _ [header] 삭제Button 추가 
![image](https://user-images.githubusercontent.com/84135850/225284219-e6b9a54e-4f10-4605-b2ac-135d2488584a.png)

  - Edit화면일때 상단 Header 삭제 하는 Button 추가 
  - useContext() => onRemove공급 받아 handleRemove 구현
    - useNavigate() => 삭제 완료 후 Home으로 가도록 구현 
  ```js
   <MyHeader ... 
    rightChild={
      isEdit && <MyButton text={"삭제하기"} type={"negative"} onClick={handleRemove} />
    } // isEdit이 true일때 삭제하기 button 보이도록 구현
   />
  ```
# 2023_03_17
### LocalStorage 감정기록 데이터베이스로 사용하기 [App.js]
  - Web Storage API LocalStorage 사용 
  - 브라우저에서 key/value쌍으로 저장하는 것 
  - LocalStorage 객체 저장 시 ` JSON.stringify()`사용하여 저장 꺼내올때는 `JSON.parse()`
  - dummyData 제거 
  - 일기 Data가 변경되는 로직을 처리하는 reducer 에서 newState가 변화할때 마다 localStorage에 넣어주도록 구현 
  - useEffect() 사용하여 마운트 될 때 localStorage에서 꺼내와서 render하도록 구현 
  
# 2023_03_17
### Component최적화
  - 불필요한 리렌더링을 막기 위해 useCallBack() , React.memo()를 사용하여 최적화 작업 진행 
### DiaryEditor.js 수정
  - 수정하기 Button Click하여 진입시 하단 Button text 변경 
### 배포 준비
  - index.html 수정 `<head>` 영역 title 및 description 수정 
  - public폴더 favicon.ico 변경
  - useEffect() 사용하여 페이지 이동 시 상단의 title변경 되도록 구현
  - localStorage에서 받아온 Data의 length가 1보다 작을때의 처리 작업 진행 [App.js]

# 2023_03_18
### Final
  - firebase사용 하여 배포
  - Open Graph 설정
  - Main.js => Main페이지 구현, Main페이지구현에 따른 경로 수정
  - Sweetalert2사용하여 Alert창 커스터마이징

