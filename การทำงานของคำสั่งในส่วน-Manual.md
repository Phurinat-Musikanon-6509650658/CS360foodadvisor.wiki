# manually deploy 
1.Create EC2 instance(amazon Linux with t2.medium or higher instance type) and 
connect your command prompt or terminal 
2.Install all requirement tools for project -sudo yum update -y -sudo yum install -y nodejs  -sudo yum install -y git  -sudo yum install -g npm@10.8.3 -sudo yum groupinstall 'Development Tools' -y -npm install -g yarn (need to install nodejs first) 
3.Clone project from GitHub to EC2 instance -git clone https://github.com/Phurinat-Musikanon-6509650658/
 CS360foodadvisor.git 
4.cd into project directory -cd CS360foodadvisor 
5.To start Strapi first cd into api directory and run this command  -yarn && yarn seed (install all dependencies for project) -yarn develop (start Strapi)
