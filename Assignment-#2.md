### * Joining spatial data of the London boroughs and fly-tipping data(.cvs file)

## **1. Data download the spatial data and CVS data.**

 1> Download the statistical GIS Boundary Files for London at London data store.
 ![image](https://user-images.githubusercontent.com/112920709/189824843-41f512c7-bb06-4f8c-a9a0-2f07e675cf3a.png)  
  
 2> Download the fly-tipping incidents
 ![image](https://user-images.githubusercontent.com/112920709/189825590-21e5cdb6-d9a0-48d2-8c0d-fc6e452e4d44.png)  

## **2. Modifying the CVS data**  
For each area the values are repeated for different year, so I changed the dataset by using PivotTable.  

 1> Open the CVS Data and Create a PivotTable.  
![image](https://user-images.githubusercontent.com/112920709/189830519-3935d7c0-03d2-48f4-8fc2-7c3b63154dfc.png)  
  
 2> As the original data was displaying incorrectly, I altered the total_action_taken to sum of..  
![image](https://user-images.githubusercontent.com/112920709/189831202-7ca9ccb7-2f16-43e1-a5c8-50bf6d7fb795.png)  
![image](https://user-images.githubusercontent.com/112920709/189867319-d25f94d2-5e13-4bf6-bbc5-b0172e2dd494.png) 

## **3. Join data**  
 1> Open QGIS and load the London_Borough_Excluding_MHW.shp  
![image](https://user-images.githubusercontent.com/112920709/189843932-8238cb34-d85c-4219-beb1-21ac2305b1b2.png)
![image](https://user-images.githubusercontent.com/112920709/189838512-ad17b0f8-051b-4df1-8770-d82d488a2dfa.png)  

2> Load the CVS file into QGIS in order to join it to a shape file  
![image](https://user-images.githubusercontent.com/112920709/189843241-4ff86ea3-0c43-4244-8eb7-91ed2356508b.png)  

 3> Join Shapefile and CVS data  
![image](https://user-images.githubusercontent.com/112920709/189866774-64d65ff1-df4d-4a81-a6c6-d268d70595d5.png)  

## **4. Export data**  
  1> I saved the London boroughs layer within the GeoPackage.  
![image](https://user-images.githubusercontent.com/112920709/189876596-6e785dd4-81cf-4754-8dd8-765a994fae9e.png)  
  
  2> I was importing the CVS data and Shapefile data into my GeoPackage.  
![image](https://user-images.githubusercontent.com/112920709/189876838-e7ab39a4-d90a-4343-8026-673cb323dee8.png)  
  
 3>  
![image](https://user-images.githubusercontent.com/112920709/189877152-2953cec4-8cb6-4d5b-8685-423f2e05f0ed.png)  
![image](https://user-images.githubusercontent.com/112920709/189878278-b3281911-80b2-4312-bd07-60a47b272a7f.png)









