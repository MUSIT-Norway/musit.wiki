* Remove all images and containers:
```
# Delete all containers
docker rm $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)
```
* First pull nodata image: ```docker pull musitproject/oracle-12c:nodata```
* Then start the nodata image with name ```orcl```: ```docker run --shm-size=4g -d -p 1521:1521 --name orcl musitproject/oracle-12c:nodata```
* Check that the container has started properly: ```docker ps | grep orcl```
* Connect to the database through IDEA with the user ```system``` with password ```manager```. sid ```orcl``` and port ```1521```
* Copy the contents of musit/docker/dev/oracle-init.sql into a new sql console
* Remember to check autocommit ON.
* Execute the contents of the sql console.
* Add test users (not provided here)
* Commit container ```orcl``` as testdata: ```docker commit orcl musitproject/oracle-12c:testdata```
* Push the new testdata tag: ```docker push musitproject/oracle-12c:testdata```