**Login into AWS Console and select EC2:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 1.png]]

A prerequisite to launching EC2 servers in AWS is an SSH key-pair. Checkout https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html to setup a key pair to use. 

**Select AMI section(US East 1 or EU West 1 regions):**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 2.png]]


**Search for deepracer in the public images:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 3.png]]


**Right click the image and select Spot Request:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 4.png]]


**To find an instance type, you can filter by GPU type:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 5.png]]


**For cost efficiency I'm using the older g2 class instead:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 6.png]]


**The g3 class is the updated version and works a bit better:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 7.png]]


**Configure Instance:**
Set a Maximum price. Set Interruption Behaviour to Stop. That way the instance is stopped when your Maximum price is no longer enough.
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 8.png]]


**Configure Instance (continued):**
Choose an availability zone. Preferable the cheapest.
Set Auto assign Public IP to Enable.
You can configure a role if you like(Optional)
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 9.png]]


**Add storage, here you can change the storage type for the data volume to Magnetic:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 11.png]]


**Select the security group you created before hand. Or create one on the fly:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 12.png]]
The Security Group will allow access to your instance to SSH into. It's simply a firewall.

**I called mine deepracer:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 21.png]]

**Then click Launch on the last page:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 13.png]]


**Select your private key you create earlier:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 14.png]]


**You should see the following, click the View Spot Requests:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 15.png]]


**If it is successful you should see green :):**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 17.png]]


**Else you will see yellow:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 18.png]]


**You can inspect the issue and increase your bid price or try a different Availability Zone:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 19.png]]

**You can delete the request:**
[[https://github.com/jarrettj/deepracer-ami/blob/master/images/Screenshot 2019-08-05 20.png]]

