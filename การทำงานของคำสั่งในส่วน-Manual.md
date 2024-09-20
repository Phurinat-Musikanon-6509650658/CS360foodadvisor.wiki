# manually deploy 
## 1.Create EC2 instance(amazon Linux with t2.medium or higher instance type) and connect your command prompt or terminal                         
 {ใช้ Amazon EC2 เพื่อสร้างอินสแตนซ์ใหม่ เลือก Amazon Linux และกำหนดประเภทของอินสแตนซ์เป็น t2.medium หรือสูงกว่า และ เชื่อมต่อกับ EC2 instance ผ่าน Command Prompt หรือ Terminal ของคุณ}

## 2.Install all requirement tools for project ติดตั้งเครื่องมือที่จำเป็น

 -sudo yum update -y                           เริ่มต้นด้วยการอัปเดตระบบ

 -sudo yum install -y nodejs                   ติดตั้ง Node.js

  -sudo yum install -y git                     ติดตั้ง Git

 -sudo yum install -g npm@10.8.3               ติดตั้ง NPM (Node Package Manager) เวอร์ชัน 10.8.3

-sudo yum groupinstall 'Development Tools' -y  ติดตั้งเครื่องมือพัฒนาทั้งหมด

-npm install -g yarn (need to install nodejs first)  ติดตั้ง Yarn (ตัวจัดการแพ็กเกจสำหรับ Node.js)

## 3.Clone project from GitHub to EC2 instance ใช้คำสั่ง Git เพื่อโคลนโปรเจกต์ไปยัง EC2 instance
-git clone https://github.com/Phurinat-Musikanon-6509650658/
 CS360foodadvisor.git 

## 4.cd into project directory ใช้คำสั่ง cd เพื่อเข้าไปในไดเรกทอรีโปรเจกต์ที่เพิ่งโคลนมา
-cd CS360foodadvisor 

## 5.To start Strapi first cd into api directory and run this command เข้าไปยังไดเรกทอรี api ของโปรเจกต์
 
-yarn && yarn seed (install all dependencies for project)         ติดตั้ง dependencies และทำการ seed ข้อมูล

-yarn develop (start Strapi)                                      เริ่ม Strapi
