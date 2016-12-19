1. Stop and remove all containers and images:

```
# Delete all containers
docker rm $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)
```

2. First pull nodata image: ```docker pull musitproject/oracle-12c:nodata```
3. Then start the nodata image with name ```orcl```: ```docker run --shm-size=4g -d -p 1521:1521 --name orcl musitproject/oracle-12c:nodata```
4. Check that the container has started properly: ```docker ps | grep orcl```
5. Connect to the database through IDEA with the user ```musit``` with password ```musit```. sid ```orcl``` and port ```1521```
6. Copy the contents of musit/docker/dev/oracle-init.sql into a new sql console
7. Remember to check autocommit ON.
8. Execute the contents of the sql console.
9. Add test users (not provided here)
10. Commit container ```orcl``` as testdata: ```docker commit orcl musitproject/oracle-12c:testdata```
11. Push the new testdata tag: ```docker push musitproject/oracle-12c:testdata```