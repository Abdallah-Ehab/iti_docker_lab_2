# Docker lab 2

## Abdallah Ehab Wageeh


### problem 1


**make 2 new volumes**

![alt text](images/image.png)


**run the two containers with the two new volumes mounted**

![alt text](images/image-2.png)


**edit the html content in /usr/share/nginx/html in the first container**

![alt text](images/image-3.png)

**run the second container nginx-2**
![alt text](images/image-4.png)

`note that we found the same html file in both the containers the volumes were mapped successfully`

**forward the ports and run the contianer in the browser**

![alt text](images/image-5.png)

![alt text](images/image-6.png)



### problem 2

**created the first container and mounted html_vol and config_vol dirs in ~/Desktop/iti_docker/lab_2**

![alt text](images/image-8.png)

**removed the container**

![alt text](images/image-9.png)

**created a new container that points to the same dirs**

![alt text](images/image-10.png)

`opening in the browser gives me forbidden for some reason`

**cat /usr/share/nginx/html/index.html**

![alt text](images/image-11.png)

`the index.html file is persistent among different containers`

`may be the problem is with the configurations of nginx`