### R STUDIO를 사용하여 London Borough 자료와 fly tipping 자료를 결합하여 geopackage에 담기

## 1. Data load  
*Shape file load
![image](https://user-images.githubusercontent.com/112920709/191171386-7bb4f7e6-63c8-460b-b391-4a8579815bab.png)  

 -summury, plot 이용하기  
![image](https://user-images.githubusercontent.com/112920709/191265811-e4f6ccf5-20b7-4c3c-8dd8-d25c4ea12467.png)

 -Geometry(Outline of the shape)   
![image](https://user-images.githubusercontent.com/112920709/191172108-1c3e0da1-194a-4024-865a-57c0b7ecc356.png)  

**CVS File load
![image](https://user-images.githubusercontent.com/112920709/191243630-2e992df1-aa10-4e3c-a931-561ec27d9086.png)  
다음과 같이 에러가 발생함. 그래서 locale(encoding="latin1")를 추가하여 오류를 해결하려 했으나 년도가 표시되지 않고 x2..로 표시됨.  
이거 어떻게 해결해야 할까요?  

![image](https://user-images.githubusercontent.com/112920709/191243915-b98e6260-41ac-4f29-a727-a12ecc6147a1.png)  

## Data join  
![image](https://user-images.githubusercontent.com/112920709/191247327-8222ffef-32e9-4ca5-bcb9-68ba781baf9c.png)  
![image](https://user-images.githubusercontent.com/112920709/191263435-aad15332-c3d0-44a0-aa4d-45ec31df83ac.png)




 


