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