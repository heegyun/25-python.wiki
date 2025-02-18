```
import pandas as pd
df = pd.read_csv("C:/Users/yeom/Downloads/주간별_초미세먼지.csv",engine='python',encoding='cp949')
df
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/9aab588d-5c8e-40ef-a006-fa72ab8f82c7)

***

#### 데이터프레임(DataFrame) 살펴보기
 * 데이터프레임의 정보: df.info()
    * 데이터프레임에 대한 전반적인 정보
    * 데이터프레임을 구성하는 행과 열의 크기, 컬럼명, 컬럼을 구성하는 값의 자료형 등을 출력
 * 데이터프레임의 크기 확인: df.shape 속성
    * (행, 열) 크기를 확인하기
    * 행의 개수 : len(데이터프레임), len(.index), .shape[0]
    * 열의 개수 : len(.column), .shape[1]
 * 데이터프레임의 원소의 총개수 : df.size 속성
 * 데이터프레임 개수 확인 : df.count()
    * Null 이 아닌 행의 개수 확인
    * axis = 'columns' : Null 이 아닌 열의 개수 확인
 * 데이터프레임의 인덱스
    * 열의 인덱스 : df.columns
    * 행의 인덱스 : df.index
    * 데이터프레임의 인덱스 변경
      * 열인덱스 명 변경: df.column = [열명인덱스]
      * 열항목 중 하나를 인덱스로 사용 : df.set_index(열명)
      * 인덱스를 일반 데이터 열로 전환 : df.reset_index()

***
````
df.info()
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/15c207b3-a6dc-4f4a-a5ff-5bbcc5ce38fb)
