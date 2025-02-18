# pandas
## python 데이터 분석 라이브러리 
  * 행과 열로 이루어진 데이터 객체를 만들어 다룰수 있게 되며 보다 안정적으로 대용량의 데이터들을 처리하는 편리한 도구
  * Numpy를 기반으로 구축되었으며 컴퓨팅 환경 내에서 다른 많은 타사 라이브러리와 잘 통합되도록 설계
  * 많은 기능을 가진 데이터 구조
     * 다양한 방식으로 색인된 데이터를 다룰수 있는 기능
     * 시계열 데이터와 비시계열 데이터를 함께 다룰수 있는 통합 자료 구조
     * 누락된 데이터를 유연하게 처리할 수 있는 기능
     * SQL 같은 일반 데이터베이스처럼 데이터를 합치고 관계연산을 수행하는 기능
## pandas 자료구조
  * Series
     * 1차원 자료 구조
     * index로 value를 구분하는 1차원 자료구조
  * DataFrame
     * 2차원 자료구조
     * DataFrame는 행과 열이 있는 테이블 데이터
# pandas 라이브러리 추가
   `import pandas as pd`
## pandas Series
  ### 리스트(list)를 시리즈(Series)변경 
  `pd.Series()`
***
    lt = [4.1,5.5,9.0,15.0,19.0,21.3]
    slt = pd.Series(lt) 
    print(slt)

 #### 리스트를 변경한 series index, values 
***
    print('Index :', slt.index)  결과 -> Index : RangeIndex(start=0, stop=6,  step=1)
    print('Index :', slt.keys()) 결과 -> Index : RangeIndex(start=0, stop=6,  step=1)
    print('value:', slt.values)  결과 -> value: [4.1 5.5 9. 15. 19. 21.3]

 ### 딕셔너리(dictionary)를 시리즈(Series)로 변경 
  `pd.Series()` 
***
    dt = {'1월':4.1,'2월':5.5,'3월':9.0,'4월':15.0,'5월':19.0,'6월':21.3}
    sdt = pd.Series(dt) 
    print(sdt)
#### 딕셔너리를 변경한 series index, values 
***
    print('Index :', sdt.index)  결과 -> Index : Index(['1월','2월','3월','4월','5월','6월'])
    print('Index :', sdt.keys()) 결과 -> Index : Index(['1월','2월','3월','4월','5월','6월'])
    print('value:', sdt.values)  결과 -> value: [4.1 5.5 9. 15. 19. 21.3]

### 시리즈(Series) 인덱스(index)변경하기
***
    ltk = ['1월','2월','3월','4월','5월','6월']
    lt = [4.1 5.5 9. 15. 19. 21.3]

#### 생성시 변경하기 
***
    slt = pd.Series(lt, index=ltk) 
    print(slt)
 
    결과
    1월 4.1
    2월 5.5
    3월 9.0
    4월 15.0
    5월 19.0
    6월 21.3

#### 생성후 변경하기 
***
    slt = pd.Series(lt) 
    slt.index= ltk
    print(slt)
 
    결과
    1월 4.1
    2월 5.5
    3월 9.0
    4월 15.0
    5월 19.0
    6월 21.3

### 시리즈(Series) 인덱싱(indexing)
  * 인덱스를 가지고 시리즈에서 특정 항목 추출

***
    ltk = ['1월','2월','3월','4월','5월','6월']
    lt = [4.1 5.5 9. 15. 19. 21.3]
    slt = pd.Series(lt)
    slt2 = pd.Series(lt, index=ltk) 
    slt[2] 결과 -> 9.0
    slt2['3월'] 결과 -> 9.0

### 시리즈(Series) 슬라이싱(Slicing)
  * 시리즈 일부를 추출하여 시리즈로 반환
  *  콜론(:), 쉼표(,) 사용
  *  조건 사용

***
    sub1= slt[1:3]
    print(sub1) 
    결과
    1   5.5
    2   9.0

    sub2= slt2['2월':'3월']
    print(sub2) 
    결과
    2월   5.5
    3월   9.0

    sub1_1= slt[1,3,5]
    print(sub1_1) 
    결과
    1   5.5
    3   15.0
    5   19.0
#### 조건 사용 
***
    print(slt) 
    결과
    0   4.1
    1   5.5
    2   9.0
    3   15.0
    4   19.0
    5   21.3
    
    slt > 10
    결과
    0   False
    1   False
    2   False
    3   True
    4   True
    5   True

    slt[slt > 10]     ==  slt[slt .values > 10]
    결과
    3   15.0
    4   19.0
    5   21.3
   
    slt[slt.index >=3]    
    결과
    3   15.0
    4   19.0
    5   21.3
    
### 시리즈(Series) 연산
  * 시리즈(Series)길이가 같고 인덱스가 같은 것끼리 연산
     *  더하기(+) : 각 값 더하기 
     *  곱하기(*) : 각 값 곱하기

***
    print(slt) 
    결과
    0   4.1
    1   5.5
    2   9.0
    3   15.0
    4   19.0
    5   21.3

    print(slt2) 
    결과
    1월 4.1
    2월 5.5
    3월 9.0
    4월 15.0
    5월 19.0
    6월 21.3
   
***

    인덱스가 다른 경우
    print(slt + slt2)
    결과
    0  Nan
    1  Nan
    2  Nan
    3  Nan
    4  Nan
    5  Nan
    1월 Nan
    2월 Nan
    3월 Nan
    4월 Nan
    5월 Nan
    6월 Nan
   
***

    slt인덱스를 slt2인덱스로 바꾼 후
    slt.index = slt2.index
   
    인덱스가 같은 경우
    print(slt + slt2)
    print(slt * slt2)
    결과
    1월 8.2
    2월 11.0
    3월 18.0
    4월 30.0
    5월 38.0
    6월 42.6

    1월 16.81
    2월 30.25
    3월 81.00
    4월 225.00
    5월 361.00
    6월 453.69

### 시리즈(Series) 기본 조회와 기초 통계 메소드
     * head(n): 상위 n개 조회, n생략 시 5개 조회
     * tail(n): 하위 n개 조회, n생략 시 5개 조회 
     * describe() : 요약 통계량 계산
     * mean() : 평균
     * max() : 최대
     * min() : 최소
     * std() : 표준편차

### 자주 사용되는 메소드
     * equals(): 시리즈와 시리즈가 같은 지 비교, 키와 값이 모두 같아야 함
     * replace(): 특정값을 가진 요소 값을 변경 
     * isin() : 시리즈에 포함된 값이 있는지 확인
     * drop_duplicates() : 중복값이 없는 시리즈 반환
     * append() : 2개 이상의 시리즈 연결
     * sort_index(ascending = True) : 인덱스로 정렬
     * sort_values(ascending = False) : 값으로 정렬
     * to_frame() : 시리즈를 데이터프레임으로 변경

***
    dt = {'1월':4.1,'2월':5.5,'3월':9.0,'4월':15.0,'5월':19.0,'6월':21.3}
    sdt1 = pd.Series(dt) 
    sdt2 = pd.Series(dt.values())

***
    print('비교: ' , sdt1.equals(std2))   결과 -> False
 
***
  
    print('변경: ')
    sdt1 = sdt1.replace(5.5,15)
    print(sdt1)
    결과
    변경 : 
    1월  4.1
    2월  15.0
    3월  9.0
    4월  15.0
    5월  19.0
    6월  21.3 

***
    print('포함: ')
    print(sdt1[sdt1.isin([15.0,9.0])])
    결과
    포함 : 
    2월  15.0
    3월  9.0
    4월  15.0

***
    
***
    print('중복제거: ')
    print(sdt1 = sdt1.drop_duplicates())
    print('중복제거반영 확인: ')
    print(sdt1)
   
    결과
    중복제거반영 확인: 
    1월  4.1
    3월  9.0
    5월  19.0
    6월  21.3 
***
