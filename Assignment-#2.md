* Joining spatial data of the London boroughs and fly-tipping data(.cvs file)

**1. Data download the spatial data and CVS data.**

 1) Download the statistical GIS Boundary Files for London at London data store.
 ![image](https://user-images.githubusercontent.com/112920709/189824843-41f512c7-bb06-4f8c-a9a0-2f07e675cf3a.png)  
  
 2) Download the fly-tipping incidents
 ![image](https://user-images.githubusercontent.com/112920709/189825590-21e5cdb6-d9a0-48d2-8c0d-fc6e452e4d44.png)  

**2. Modifying the CVS data**  
For each area the values are repeated for different year, so I changed the dataset by using PivotTable.  

 1) Open the CVS Data and Create a PivotTable.  
![image](https://user-images.githubusercontent.com/112920709/189830519-3935d7c0-03d2-48f4-8fc2-7c3b63154dfc.png)  
  
 2) As the original data was displaying incorrectly, I altered the total_action_taken to sum of..  
![image](https://user-images.githubusercontent.com/112920709/189831202-7ca9ccb7-2f16-43e1-a5c8-50bf6d7fb795.png)  
![image](https://user-images.githubusercontent.com/112920709/189834686-72522023-d014-464b-859e-4f4607d4ff51.png)  

**3. Join data**  
 1) Open QGIS and load the London_Borough_Excluding_MHW.shp
![image](https://user-images.githubusercontent.com/112920709/189837308-a47f33cc-6557-453f-8a05-148c60e3e9f6.png)




