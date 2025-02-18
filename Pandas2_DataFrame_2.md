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
````
# 데이터프레임의 크기 확인
print('데이터프레임(행, 열) : ', df.shape)
print('데이터프레임 행 개수 len : ', len(df))
print('데이터프레임 행 개수 len : ', len(df.index))
print('데이터프레임 행 개수 shape : ', df.shape[0])
print('데이터프레임 열 개수 len : ', len(df.columns))
print('데이터프레임 열 개수 shape : ', df.shape[1])
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/0c30712f-4e6c-4b3a-a403-09f0f873d5ce)
````
# 데이터프레임 각 열의 개수 확인
print(df.count())
print('-'*20)
print(df.count(axis='columns')) # axis = 0은 행의 갯수, axis=1or columns는 열의 갯수를 말함
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/e64f9edc-21d3-41cf-af57-fab6beeeab73)
````
# 데이터프레임의 원소의 총 개수
print(df.size)
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/9a4d9724-44ba-4cad-afe2-53714d3a48e6)
````
# 데이터프레임의 인덱스
print('열인덱스 : ', df.columns)
print('행인덱스 : ', df.index)
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/fdea385d-5acc-4c62-89b1-5825c7f73718)
````
# df['지역']
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/88ee2a8a-2a8f-4558-a523-bf8f7eacd599)
