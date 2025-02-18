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
````
# 열명의 공백 제거
df.columns = [item.strip() for item in df.columns]
df.columns
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/4fa37dc1-192d-4c72-bdac-d89241d9f45c)
````
# 지역 컬럼을 행 인덱스로 지정
df = df.set_index('지역')
df
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/4556def9-9a87-4e0f-bf31-f33cc81b5627)
````
df.index
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/d9b60aad-ca58-4816-9477-c4582609dfe9)
````
# 인덱스를 일반 데이터 열로 전환
df =  df.reset_index()
df
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/a5a7b9d8-1fca-438d-89bf-b8003524890e)

***
#### 데이터프레임 인덱싱(Indexing)과 슬라이싱(Slicing)
````
df = df.set_index('지역')
df.head()
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/1b4323da-07d0-4a68-89e0-e7fbe45641a8)

***

#### df[]
  * 특정 열 가져오기: df[열인덱스], df[열인덱스 리스트]
  * 특정 행 가져오기: df[시작행인덱스: 종료행인덱스] 
````
# 특정 열 가져오기
df['주간평균']
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/08b306af-3bf6-4ae3-83db-ca04aab4e0a0)
````
df[['주간평균', '최저값']]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/6f28c687-19e6-49a2-8d1f-525968a26054)
````
# 특정행 가져오기
df['부산':'인천']
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/2db4b69e-d99c-46ba-bc5c-57fcf854ad5a)

***
#### df.loc[행인덱스, 열인덱스]
  * 특정 열 가져오기 : df.loc[:,열인덱스]
  * 특정 행 가져오기 : df.loc[행인덱스, :]
  * 특정 항목 가져오기 : df.loc[행인덱스, 열인덱스]
````
# 특정 열명 가져오기
df.loc[:, '최저값'] # :의 의미는  모든 행의 자리에 있는 최저값 열 가져오기
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/b9ac2a13-fce1-4361-8e1d-45d350460cec)
````
df.loc[:,'주간평균':'최저값']
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/def8f4c7-46a7-4c99-9f17-6793ad333b3f)
````
# 특정 행 가져오기
df.loc['부산',:]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/f5f0cfb2-621e-4c06-ae08-dc59650de198)
````
df.loc[['부산','인천'],:]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/23fffbe9-36ac-482d-b5ed-ab68504a1c8a)
````
df.loc['부산':'인천',:]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/744e381e-687a-4c7e-94b2-923b857cf099)
````
# 특정 항목 가져오기(부산 지역의 주간평균값만)
df.loc['부산','주간평균']
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/a3434289-c852-4951-bec7-a2845fa184cb)
````
# 특정 항목 가져오기(부산,인천지역의 주간평균,최저값만)
df.loc[['부산','인천'],['주간평균','최저값']]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/993fdb40-2284-4e3b-9e95-8642ef87b8da)
````
df.loc['부산':'인천','주간평균':'최저값']
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/bf4a64f8-6f44-4e32-8fcc-04708be077a5)

***
#### df.iloc[행인덱스순서, 열인덱스순서]
  * 특정 열 가져오기 : df.loc[:,열인덱스순서]
  * 특정 행 가져오기 : df.loc[행인덱스순서, :]
  * 특정 항목 가져오기 : df.loc[행인덱스순서, 열인덱스순서]
````
# 특정 열 가져오기
#df.loc[:, '최저값'] #  최저값 열의 위치값은 2번째임
df.iloc[:, 2]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/9d1a200f-49f8-4393-8e1c-9e64895bcb58)
````
#df.loc[:,'주간평균':'최저값']
df.iloc[:,0:2]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/6e9eb488-b5fe-4667-b377-0823c2fa13fe)
````
# 특정 행 가져오기
#df.loc['부산',:]
df.iloc[1,:]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/15047371-0332-4f5d-9294-b9c269c17396)
````
#df.loc['부산':'인천',:]
df.iloc[1:4,:]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/dbc5596a-bac0-458a-a5aa-18139ce4c045)
````
#특정 항목 가져오기
#df.loc['부산','주간평균']
df.iloc[1,0]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/927ebccb-706f-4d6e-b34d-c1863d4b87c8)
````
# 특정 항목 가져오기(부산,인천지역의 주간평균,최저값만)
#df.loc[['부산','인천'],['주간평균','최저값']]
df.iloc[[0,3],[0,2]]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/1768e77a-be90-4789-bf8b-3833e9bb1864)
````
#df.loc['부산':'인천','주간평균':'최저값']
df.iloc[1:4,0:3]
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/d83332ab-b76d-4a91-a477-99ea6663d227)
***
#### 데이터프레임(DataFrame)기본 조회와 기초 통계 메소드
  * head(n): 상위(n)개 조회, n생략시 5개 조회
  * tail(n): 하위(n)개 조회, n생략시 5개 조회
  * describe() : 요약 통계량 계산
  * mean() : 평균
  * max() : 최대
  * min() : 최소
  * std() : 표준편차
***
````
df.head(2)
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/6caa99c9-f436-4b05-95f5-d4c3661d5ecf)
````
df.tail(2)
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/300c76d9-8cff-4735-bba2-636b9f5a409a)
***
#### 자주 사용되는 메소드
  * 행열 전환: df.T
  * 정렬
     * 행열 인덱스 정렬: df.sort_index(axis=n), n 생략 또는 0: 행, 1:열
     * 행열 값 정렬: df.sort_values()
````
df
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/00ec7bff-5140-43c1-9000-efbdf685a108)
````
df.T
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/4c7ecb26-64c7-45d9-b84f-9c060e813bf8)
***
#### 데이터프레임으로 그래프 그리기
````
import matplotlib.pyplot as plt
````
````
import matplotlib.pyplot as plt
plt.rc('font', family='Malgun Gothic')
plt.rcParams['axes.unicode_minus'] = False
df.plot(figsize=(10,7))
plt.show()
````
##### 실행 결과
![image](https://github.com/user-attachments/assets/bc140683-b585-4f31-bca2-a1aeb78f831f)
