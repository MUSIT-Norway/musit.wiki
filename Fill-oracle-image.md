1. Stop and remove all containers and images:

```
# Delete all containers
docker rm $(docker ps -a -q)
# Delete all images
docker rmi $(docker images -q)
```

1. First pull nodata image: ```docker pull musitproject/oracle-12c:nodata```
2. Then start the nodata image with name ```orcl```: ```docker run --shm-size=4g -d -p 1521:1521 --name orcl musitproject/oracle-12c:nodata```
3. Check that the container has started properly: ```docker ps | grep orcl```
4. Connect to the database through IDEA with the user ```musit``` with password ```musit```. sid ```orcl``` and port ```1521```
5. Copy the contents of musit/docker/dev/oracle-init.sql into a new sql console
6. Remember to check autocommit ON.
7. Execute the contents of the sql console.
8. Add test users (not provided here)
9. Commit container ```orcl``` as testdata: ```docker commit orcl musitproject/oracle-12c:testdata```
10. Push the new testdata tag: ```docker push musitproject/oracle-12c:testdata```