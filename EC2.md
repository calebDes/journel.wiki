1.) first set up an instance watch this video to see how: https://drive.google.com/file/d/17w3UaXRfGKVcjVw2Q9iQik7SJ0vXhdVk/view?usp=sharing

2.) next ssh in this was where I ran into trouble because the majority of my experience I have only used ssh with putty/cmd in virtual machines watching the video confused me with the chrome PowerShell and I completely forgot I could cmd ssh in (that's why this lab was late) I used this command: 
"ssh ec2-user@ec2-100-25-143-117.compute-1.amazonaws.com -i Desktop/SYS265.pem" 
**Be Aware of File location for key**

3.) update system with "sudo yum update"

4.) install python version 3.8.3 "sudo yum install python38" and check version with "python3 --version"

5.) start http server on port 9000: mkdir x , cd x/ , then python3 -m http.server 9000

6.) go to ec2 security groups on the instance in the inbound rules add rule that allows port 9000 on all ip's in. 

7.) start windows server instance 

8.) repeat step 6 but this time make the port 3389 for RDP

9.) get windows username and password: from instances click actions > security > get windows password. Then open your key from your files to decrypt it

10.) using the values from step 9 rdp into the windows server and when prompted to sign use a different user with those values 

