### Following steps were followed to provision an RDS MySQL Instance in AWS.

Login to AWS Management Console, and select RDS under database section.

![](https://www.dropbox.com/s/12pas56xk3t7er2/rdsinst0.png?raw=1)

Click on 'Launch DB Instance' to create a new Database Instance.

![](https://www.dropbox.com/s/pkdy1th6mxqhbr4/rdsinst1.png?raw=1)

Select MySQL.

![](https://www.dropbox.com/s/ppits68xvtmw4up/rdsinst2.png?raw=1)

Select MySQL under Dev/ Test.

![](https://www.dropbox.com/s/lssehgtnqxhzqbq/rdsinst3.png?raw=1)

Select the DB Instance Class that you prefer. We have selected 'db.t2.medium'.

![](https://www.dropbox.com/s/88o4ctkyk8kgo96/rdsinst4.png?raw=1)

Provide your preferred DB Instance Identifier, Master Username, Master Password and click Next.

![](https://www.dropbox.com/s/6shegurm2nwnm3e/rdsinst5.png?raw=1)

You may continue with the default values for Network & Security and provide your preferred Database Name.

![](https://www.dropbox.com/s/li496cxi96dfvd4/rdsinst6.png?raw=1)

Provide your preferred database Port. The default for MySQL is 3306. Leave the other parameters to default.

![](https://www.dropbox.com/s/jigz5zk5gztlrr1/rdsinst7.png?raw=1)

Click 'Launch DB Instance' to launch the DB instance.

![](https://www.dropbox.com/s/0fp1ibbl6tftx1f/rdsinst8.png?raw=1)

Once the DB instance is up, you may get the connection endpoint for the database from the RDS Dashboard --> Instances page by expanding your instance list item.

![](https://www.dropbox.com/s/anf9n5y8rk69a56/rdsinst9.png?raw=1)

Verify that the DB instance has the sufficient inbound network allowance by checking the Security Group rule by hovering on the info (i) icon next to the endpoint. Typically to allow from all networks use the 0.0.0.0/0 rule of the type CIDR/IP - Inbound.

![](https://www.dropbox.com/s/jx6kqe1u6s174u5/rdsinst10.png?raw=1)

You can always modify the rule by first clicking on the security group listed above, select the appropriate box for group and select Actions --> Edit Inbound rules.

![](https://www.dropbox.com/s/g3puq58bmtbqekt/rdsinst11.png?raw=1)

Source may be set to Anywhere => 0.0.0.0/0

![](https://www.dropbox.com/s/oyn8wavc053shhs/rdsinst12.png?raw=1)