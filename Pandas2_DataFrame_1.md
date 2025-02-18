* DataFrame
     * 2차원 자료구조
     * 행과 열이 있는 테이블 데이터
# pandas 라이브러리 추가
   `import pandas as pd`
## pandas DataFrame
  ### 리스트(list)를 데이터프레임으로(DataFrame)으로 변환 
  `pd.DataFrame()`
***
    area = ['서울','부산','대구','인천','광주','대전','울산','세종','경기','강원','충북','충남','전북','전남','경북','경남','제주']
    pm25_avg = [20,13,15,20,19,16,14,18,20,14,19,23,23,14,15,13,14]
    pm25_max = [22,18,18,30,23,20,16,19,27,18,26,29,30,27,23,17,16]
    pm25_min = [16,10,11,12,15,12,11,17,13,9,14,19,14,10,8,9,11]

 #### 리스트를 데이터프레임으로 변환
```
import pandas as pd
area = ['서울','부산','대구','인천','광주','대전','울산','세종','경기','강원','충북','충남','전북','전남','경북','경남','제주']
pm25_avg = [20,13,15,20,19,16,14,18,20,14,19,23,23,14,15,13,14]
pm25_max = [22,18,18,30,23,20,16,19,27,18,26,29,30,27,23,17,16]
pm25_min = [16,10,11,12,15,12,11,17,13,9,14,19,14,10,8,9,11]  

df = pd.DataFrame() # 빈 데이터 프레임 생성
df['지역'] = area # 열추가
df['평균'] = pm25_avg 
df['최대'] = pm25_max
df['최소'] = pm25_min
df
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/12be5257-3e34-4077-ab42-5f234ede51bd)
````
df['지역']
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/116a98ab-ee08-43c2-a2f7-d913f1cb43cf)
````
type(df['지역']) 
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/81891ad9-d5ec-4614-a858-141bad1d8d48)
### 외부 데이터 가져오기
  * csv 읽기
    * 한글 파일명을 사용할 경우: df = pd.read_csv('파일명', engine='python')
    * 파일 내용 한글이 깨지는 경우: df = pd.read_csv('파일명', engine='python', encoding='cp949')
     ```
     df = pd.read_csv('파일명')
     ```
 * 엑셀 읽기
    * 한글 파일명을 사용할 경우:  df = pd.read_excel('파일명')
     ```
     df = pd.read_excel('파일명')
     ```