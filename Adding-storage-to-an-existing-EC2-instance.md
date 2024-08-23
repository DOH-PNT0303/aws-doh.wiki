Let's say you're interested in adding additional storage to an existing EC2 instance. 

The steps you'll need to follow are: 

https://docs.aws.amazon.com/ebs/latest/userguide/ebs-using-volumes.html

https://devopscube.com/mount-ebs-volume-ec2-instance/

1. Create a Volume via EC2 service of your preferred size and type 
2. Select the created volume and right click to attach 
3. Select the ec2 instance you would like to attach the volume to 
** recommend to name the volume something from sdf-p
4. login to ec2 instance and list available disks 
```lsblk```
5. Check if the volume has any data
```sudo file -s /dev/xvdf```

If the output shows: ```/dev/xvdf: data``` it means your volume is empty  
6. Format the volume to either ext4 or xfs format 

```sudo mkfs -t ext4 /dev/xvdf```
```sudo mkfs -t xfs /dev/xvdf```

7. Create a directory of your choice to mount our new ext4 volume. I am using the name ```newvolume```. You can name it something meaningful to you.
```sudo mkdir /newvolume```

8. Mount the volume to “newvolume” directory using the following command.

```sudo mount /dev/xvdf /newvolume/```

9. ```cd``` into ```newvolume/``` directory and check the disk space to validate the volume mount.

```cd /newvolume```
```df -h ```



If you come across "permission denied" access to the newly created folder ```newvolume/``` you need to modify the permissions associated with that folder. To do so run: ```sudo chmod 777 /newvolume```


If you're connecting this to your google chrome remote desktop your ```newvolume/``` folder should be located in your ```Other Locations``` folder where you can interact with it. 