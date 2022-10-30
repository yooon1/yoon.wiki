## 문제
런던의 행정 구역 별 호텔 수 표현하기


## 풀이
### 1. 자료 다운로드  
1)OSM 데이터 다운로드  
![image](https://user-images.githubusercontent.com/112920709/198886662-55409305-ffd9-4e60-b0c2-21b513b2d76f.png)  
  
2)London boroughs 데이터 다운로드  
![image](https://user-images.githubusercontent.com/112920709/198886766-93621c48-d142-4c88-8dc8-b693a14b4ec6.png)  
  
3)World cities 데이터 다운로드  
![image](https://user-images.githubusercontent.com/112920709/198886908-bed17a4b-d42c-4579-8921-ba82ecbb5cdf.png)  
  
4)Airbnb 데이터 다운로드  
![image](https://user-images.githubusercontent.com/112920709/198887008-338137e7-7370-4b3d-a2e0-2ebcf3e8c62a.png)  

  
### 2. london boroughs 파일과 OSM 파일 불러오기  
1)geopackage에 두 파일 저장하기  
![image](https://user-images.githubusercontent.com/112920709/198887338-6d872fca-30ba-475d-8dea-2851486cf2d1.png)  
  
2)OSM 좌표 변경하기
OSM 자료와 London boroughs 자료의 좌표계가 일치하지 않다. 따라서 OSM 자료의 좌표계를 ESPG:27700으로 바꿔준다. 재투영된 OSM자료를 Geopackage로 저장하고 기존의 OSM 레이어를 삭제한다.
  
![image](https://user-images.githubusercontent.com/112920709/198889598-4c736eee-29cd-4119-a927-1a3f1e08899e.png)  
  
  
3)OSM에서 hotel자료만 추출하기  
![image](https://user-images.githubusercontent.com/112920709/198890177-d9a15cee-2822-4b67-9b5b-b7dbcb05d469.png)  
  
4)London borough 자료에만 있는 hotel로 추출  
osm에서 정의하는 런던과 London boroughs에서 정의하는 런던이 다를 수 있으므로 "위치로 추출" 기능으로 London boroughs에서 정의하는 런던에 있는 호텔로 범위를 분명히 한다.  
![image](https://user-images.githubusercontent.com/112920709/198890536-a42e22d9-74ce-4267-a468-e7c45c3b29c9.png)  
  
5)호텔의 수를 읽고 London boroughs에 저장하기  
"위치를 이용하여 속성을 결합(요약)"을 이용하여 osm 자료의 행정구역 별 호텔의 수를 읽어 london boroughs자료에 저장한다.  
![image](https://user-images.githubusercontent.com/112920709/198891176-6f911fea-aa9d-4176-b881-84eaabd47b22.png)  
![image](https://user-images.githubusercontent.com/112920709/198891289-b30e6407-8073-4dec-bad8-79988754e80d.png)  
  
6)Airbnb 자료 읽고 좌표 바꾸기
![image](https://user-images.githubusercontent.com/112920709/198891687-0e865187-a4a5-4380-adea-2d24bd47d7d6.png)  
![image](https://user-images.githubusercontent.com/112920709/198891772-6a6834d4-e1f0-4ad9-aeac-ba798db65af5.png)  
  
7)Airbnb 자료 365일 이용 가능한 모든 숙소 추출  
"표현식으로 추출"을 사용한다.  
![image](https://user-images.githubusercontent.com/112920709/198892696-cd9cdd19-96af-4e83-8f15-8a9c8574d9c8.png)
  
  
8)Airbnb 자료 위치로 추출  
Airbnb 자료가 정의하는 런던과 london boroughs가 정의하는 런던이 다르므로 "위치로 추출" 기능을 이용한다  
![image](https://user-images.githubusercontent.com/112920709/198892822-56d27d79-7ff9-42be-830b-e2d1dae59b6f.png)  
![image](https://user-images.githubusercontent.com/112920709/198892776-4d8c7aca-1fde-435c-ad16-165a64371013.png)  
  
9)Airbnb 자료 londonborough와 결합하기  
![image](https://user-images.githubusercontent.com/112920709/198893602-62257075-2285-4208-ae64-04e418323bc7.png)  
  
### 3. 스타일 입히기  
1) 레이어 속성  
![image](https://user-images.githubusercontent.com/112920709/198893829-cd3e97bb-7799-4962-ba91-8d061dc44b68.png)  
![image](https://user-images.githubusercontent.com/112920709/198895960-4e3e2db4-f834-437f-8cce-17002252e6b0.png)  
  
2)인쇄 조판  
![image](https://user-images.githubusercontent.com/112920709/198897653-1a4c8f06-41fd-490d-91eb-ce26f28fc16d.png)
![image](https://user-images.githubusercontent.com/112920709/198898212-359bf5b5-39f5-4b68-b592-e85ba6b04f75.png)  
![image](https://user-images.githubusercontent.com/112920709/198899403-8f7b14e9-7950-4fad-bd99-1729b2ab15fb.png)

### 4. Export  
  ![image](https://user-images.githubusercontent.com/112920709/198899577-84acf684-a20a-4846-8c52-8dfacfc9e2d4.png)

















 







