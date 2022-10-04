# Assignment 4  
## 문제
 gadm36_AUS.gpkg 다운 받고, 내용 보기

- 이 자료의 투영 정보 확인하기

- EPSG 코드로 CRS 설정하기

- 다른 CRS로 재투영하기

- WorldClim data 다운받기

- 1월부터 12월까지의 평균 온도 자료 R로 불러들이기

- raster stack하기

- 호주의 주요도시 위치 및 이름 설정하기

- raster::extract() 함수로 주요도시의 매월 평균온도 추출하기

## 풀이
### 1. gadm36_AUS.gpkg 다운로드 및 투영 정보 확인하기
![image](https://user-images.githubusercontent.com/112920709/193778261-cf7bdcd9-5d04-4a37-b22f-52708fae9f2d.png)

### 2. ESPG 코드로 CRS설정하기
지리 공간 데이터를 분석할 때는 좌표계와 좌표참조시스템(CRS)를 먼저 설정해야 한다.  
EPSG는 전세계의 다양한 좌표계를 표준 코드화하여 최대한 많은 정보를 압축하여 제공하는 방식이다. 따라서 EPSG에서 우리가 사용할 WGS-84좌표계 코드로 CRS를 설정한다.  
EPSG에서 WSG-84의 코드는 4326이다.  

 ![image](https://user-images.githubusercontent.com/112920709/193783705-4f673bd6-9196-4a03-8862-dcc8faddf116.png)

### 3. 다른 CRS로 재투영하기
위도와 경도는 각도의 개념이다. A지역과 B지역 사이의 거리가 몇 km인지 구할 때 WGS-84를 사용하면 두 지역의 각도 차를 알려준다. 하지만 우리는 각도보다는 길이 단위가 편하기 때문에 새로운 CRS로 변형해준다.
![image](https://user-images.githubusercontent.com/112920709/193787647-0984fc12-1db3-4bf7-943d-59f80c458d3c.png)  
위의 그림과 같이 WGS-84로 설정된 CRS가 호주 지역 좌표계인 GDA-94로 바뀌면서 위도와 경도로 표시된 지리 정보가 길이 단위로 바뀐 것을 확인할 수 있다.  


### 4. Worldclim data (Raster 데이터 활용하기)

![image](https://user-images.githubusercontent.com/112920709/193791222-968f7a93-5190-4ea5-a73c-34d7e70ba888.png)  
그림에서 말하는 10, 5, 2.5.. minutes는 레스터 자료의 격자 크기를 뜻한다.  

![image](https://user-images.githubusercontent.com/112920709/193799186-7d265071-2c09-495f-bb53-3a96db186f38.png)  
Worldclim에서 다운 받은 레스터 파일 중 1월 달의 데이터를 읽어 변수 jan에 저장하고 plot을 해서 전 세계 1월달 평균 기온 레스터 자료를 얻었다. 똑같은 방법으로 1~12월까지의 모든 데이터를 저장한다.  

![image](https://user-images.githubusercontent.com/112920709/193801332-33e33463-6d4b-4383-8948-c01e90cd7dec.png)

기존의 좌표계가 아닌 다른 좌표계를 적용하기 위해서는 재투영 과정을 거쳐야 한다. 여기서는 Mollweide 투영을 사용한다.  
newproj 변수에 Mollweide 투영에 관한 정보를 저장한다. 또한 1월의 평균 온도의 레스터 데이터 자료가 변수 jan에 저장되어 있으므로 jan을 newproj로 넘겨 처리해주면 다음과 같은 자료를 얻을 수 있다.
![image](https://user-images.githubusercontent.com/112920709/193803301-6ccc8697-bb3c-4f4a-8b08-619ff382690b.png)  

![image](https://user-images.githubusercontent.com/112920709/193804846-12f53f74-09f6-48ce-90fe-821a08a7c2e9.png)  


### 5. Raster stack  
월 평균 기온의 모든 레스터 자료들을 가져온 뒤, 변수 worldclimtemp에 월 평균 기온을 stack한다.
![image](https://user-images.githubusercontent.com/112920709/193809677-eb201875-525e-40f1-8cb3-3f1dd5bba3d7.png)
![image](https://user-images.githubusercontent.com/112920709/193809888-903777b7-84f6-4075-b8d4-2116246d3c40.png)  
그리고 worldclimtemp 안의 이름을 월로 바꿔주고, 바뀐 이름으로 자료를 불러오면 다음과 같다.
![image](https://user-images.githubusercontent.com/112920709/193810726-ff811439-e430-4607-834c-ded21d95a498.png)


### 6. 호주 도시 위치 및 이름 정하기  
![image](https://user-images.githubusercontent.com/112920709/193813438-e1e61e02-0863-404a-a0e1-af0a6137b4c0.png)


### 7. raster::extract() 함수로 호주 주요 도시의 매월 평균 온도 추출하기  
![image](https://user-images.githubusercontent.com/112920709/193814442-4d6c738c-2797-4cd4-ae12-7171d5becb50.png)











