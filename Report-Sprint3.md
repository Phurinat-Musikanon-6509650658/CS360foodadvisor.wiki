# Sprint Summary Report: Sprint 3

**ชื่อกลุ่ม:** passFgotA

**สมาชิกในกลุ่ม:**  
1. นายธนาเดช ปานเนียม 6509650435 (หมี)
2. นายพีร พ่วงพี 6509650617 (พี)  
3. นายภัทรพล ขาวฟ่อน 6509650625 (บูม)  
4. นายภาณุวัฒน์ คงมาก 6509650633 (เพชร)
5. นายภูริณัฐ มุสิกานนท์ 6509650658 (ปูม)  

**ช่วงเวลาดำเนินงาน:** 29 พฤศจิกายน 2567 - 6 ธันวาคม 2567  

## การสรุปงานที่ทำใน Sprint (Summary of Tasks Completed)

ใน Sprint 3 กลุ่มของเราได้ทำงานดังนี้:
1. **Docker Container:**     
   - **พี/ปูม/หมี:** เขียน Dockerfile สำหรับ front-end
   - **ปูม:** เพิ่ม Token และ Username ของ Docker ไว้ใน Secret Action
   - **เพชร/บูม:** ทำการตรวจสอบบน Git Action ว่าทำงานได้ตามปกติไหม

2. **การทำ CI**    
   - **พี/ปูม/หมี:** ทำการ clone Project Foodadvisor จากนั้นสร้าง repo ตัวเองขึ้นมาใหม่เพื่อทำการเพื่อทำการ run workflows
   - **พี/ปูม/หมี:** ถ้ารัน workflows บน repo ตัวเองผ่าน ให้ทำการ pull requests และ การแก้ไขไฟล์ชื่อ CIworkflow.yml บน branch master 
   - **ปูม: ** ทำการ merge branch จาก develop_docker_ci ไปยัง branch master
   - **ทุกคน:** ตรวจสอบบน Git Action ว่า workflows ชื่อ CIworkflow.yml สามารถรันผ่านป่าว เมื่อรันผ่านแล้ว ถือว่าเป็นการจบกระบวนการ

3. **การทำ CD:**       
   - **พี:** ทำการ clone Project Foodadvisor จากนั้นสร้าง repo ตัวเองขึ้นมาใหม่เพื่อทำการเพื่อทำการ run workflows
   - **พี:** ถ้ารัน workflows บน repo ตัวเองผ่าน ให้ทำการ pull requests และ ทำการแก้ไขไฟล์ชื่อ CDworkflow.yml บน branch master
   - **ปูม: ** ทำการ merge branch จาก develop_cd_workflow ไปยัง branch master
   - **ทุกคน:** ตรวจสอบบน Git Action ว่า workflows ชื่อ CIworkflow.yml สามารถรันผ่านป่าว เมื่อรันผ่านแล้ว ถือว่าเป็นการจบกระบวนการ

4. **Document:**     
   - **ปูม/เพชร:** ช่วยกันเขียน readME sprint3
   - **ปูม/บูม:** ช่วยกันเขียน wiki
   - **ปูม/เพชร/บูม:** ทำ Project Report Submission (PDF) 
   - **หมี:** แก้ไข readME จาก comment ของอาจารย์และพี่ TA เน้นแก้ไขตาม Rubric ของ Sprint1 และ Sprint2

5. **ประเมินการทำงานร่วมกันระหว่างสมาชิกในกลุ่ม และจัดทำสรุปการดำเนินงานของ Sprint 3**      
   - ทีมใช้ GitHub Project ในการแบ่งงาน , ติดตามสถานะงาน และ มอบหมายหน้าที่อย่างชัดเจน 
   - มีการรายงานความคืบหน้าอย่างสม่ำเสมอในไลน์และนัดกันทำงานใน Discord
   - ทางทีมได้นำคำแนะนำที่อาจารย์และ TA มาปรับใช้ใน sprint3 นี้ได้อย่างสมบูรณ์แบบ
  
## การวิเคราะห์ปัญหาและการแก้ไข (Problem Analysis and Solutions)   
1. การแก้ Hard code 
   - Problem : ไฟล์ yml ที่เราเขียนการรันทั้ง CIworkflow และ CDworkflow เมื่อ commit ขึ้นไปแล้ว Git Action ขึ้นรันไม่ผ่าน
   - Solution : แก้ไขและทำการ copy file yml จาก Branch develop_docker_ci และ develop_cd_workflow จากนั้นทำการ merge เข้า branch main Git Action ถึงจะขึ้น

## การประเมินผลของทีม (Team Evaluation)

1. **การทำงานร่วมกัน:**  
   - ทีมใช้ GitHub Project ในการแบ่งงาน , ติดตามสถานะงาน และ มอบหมายหน้าที่อย่างชัดเจน 
   - โดยมีการรายงานความคืบหน้าอย่างสม่ำเสมอในไลน์และนัดกันทำงานใน Discord อย่างสม่ำเสมอ   
   - ถึงแม้สมาชิกในทีมไม่ว่างตรงกัน มีแต่มีปูมคอยแบ่งงานและประสานงานอยู่ตลอดทำให้งานเสร็จลุล่วงไปตามเป้าหมาย

2. **การสื่อสาร:**  
   - ถึงแม้สมาชิกในทีมไม่ว่างตรงกัน มีแต่มีปูมคอยแบ่งงานและประสานงานอยู่ตลอดทำให้งานเสร็จลุล่วงไปตามเป้าหมาย

## การวิเคราะห์การทำงานของทีมและบทเรียนที่ได้ (Team Collaboration and Lessons Learned)

1. **การทำงานเป็นทีม:**  
   - การทำงานที่ราบรื่นได้ มาจากการสื่อสารที่ดีคือเวลามีปัญหาหรือติดอะ ให้ทำการบอกคนในทีมในทันทีเพื่อหาแนวทางในการแก้ไขด้วยกันทำให้งานเดินไวขึ้นและสำเร็จไปในที่สุด

2. **การแบ่งงานภายในทีม**
   - ในรอบนี้มีการแบ่งงานช้า เพราะเนื่องจากหลายๆคนติดสอบ ทำงานกลุ่มอื่นทำให้การนัดมาทำงานเป็นไปได้ยาก เลยทำให้สื่อสารได้ยากลำบาก เลยแบ่งงานโดยให้ทำหัวข้อละคนไปเลยได้แก่ ทำ CI , CD และ การแก้ไข doc ทั้งหมด

3. **บทเรียนที่ได้และแผนในการพัฒนาการทำงาน:**  
   - การตั้งค่า CI/CD Pipeline บน GitHub โดยใช้ GitHub Actions
   - การจัดการ Docker Containers และ docker compose  
   - เพิ่ม Docker Token และ Username ใน GitHub Secrets ในการใช้งาน Docker Hub   
   - สมาชิกในทีมมีความรับผิดชอบกับภาระงานมากขึ้น

Team Report and Peer Review - [ProjectReport&&PeerReview_TeampassFgotA.pdf](https://github.com/user-attachments/files/18041230/ProjectReport.PeerReview_TeampassFgotA.pdf)
