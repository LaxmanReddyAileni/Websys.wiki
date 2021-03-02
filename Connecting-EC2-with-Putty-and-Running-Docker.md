# 1) Login EC2 instance using Putty
Open Putty give Ip4 DNS address of Instance in Host Name and load ppk file in Auth as shown in below.<br>
![Putty](https://photositeprojectlaxman.s3.amazonaws.com/Putty1.PNG)
![Putty](https://photositeprojectlaxman.s3.amazonaws.com/putty2.PNG)
# 2)Install and run Docker<br>
By giving following commands in terminal<br>
sudo snap install docker<br>
sudo docker login<br>
sudo docker pull laxmanreddy403/photositeproject:1.0<br>
![cmd](https://photositeprojectlaxman.s3.amazonaws.com/cmdALL.PNG)
sudo docker run -p 3000:3000 -t laxmanreddy403/photositeproject:1.0<br>
![cmdd](https://photositeprojectlaxman.s3.amazonaws.com/cmdALL2.PNG)
