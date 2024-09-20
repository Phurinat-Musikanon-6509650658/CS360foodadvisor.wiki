# Bash Script
```
#!/bin/bash                            สคริปต์ควรทำงานในเชลล์ Bash
check_status() { 
  if [ $? -ne 0 ]; then 
    echo "Error: $1 failed. Exiting." 
    exit 1 
  fi 
}                                      กำหนดฟังก์ชันชื่อ check_status ซึ่งจะตรวจสอบสถานะการออกจากคำสั่งล่าสุด ($?) หากไม่เท่ากับศูนย์ (แสดงว่าเกิดข้อผิดพลาด) จะพิมพ์ข้อความผิดพลาดที่มีอาร์กิวเมนต์ที่ให้มา ($1) และออกจากสคริปต์ด้วยสถานะ 1
# Update package 
echo "Updating package..." 
sudo yum update 0-y                    พิมพ์ข้อความเกี่ยวกับการอัปเดตแพ็กเกจและจากนั้นรันคำสั่ง yum update โดยใช้ธง -y เพื่อตอบ "ใช่" โดยอัตโนมัติ
# install node.js 
install_node() { 
  echo "Intalling Node.js..." 
  sudo yum install -y nodejs 
  clear 
  check_status "Node.js installation" 
}                                      ฟังก์ชันนี้พิมพ์ข้อความ ติดตั้ง Node.js โดยใช้ yum ล้างหน้าจอและตรวจสอบสถานะการติดตั้ง
# install git 
install_git() { 
  echo "Installing git..." 
  sudo yum install -y git 
  clear 
  check_status "Git installation" 
}                                      คล้ายกับ install_node ฟังก์ชันนี้ติดตั้ง Git และตรวจสอบสถานะหลังการติดตั้ง
# install npm v10 
install_npm() { 
  echo "Installing npm..." 
  sudo npm install -g npm@10.8.3 
  clear 
  check_status "npm installation" 
}                                      ฟังก์ชันนี้ติดตั้งเวอร์ชันเฉพาะของ npm แบบ global โดยใช้ npm ล้างหน้าจอและตรวจสอบสถานะการติดตั้ง
# install dev tool 
install_devtool() { 
  echo "Installing Development Tool..." 
  sudo yum groupinstall 'Development Tools' -y 
  clear 
  check_status "Development tools installation" 
}                                      ฟังก์ชันนี้ติดตั้งกลุ่มเครื่องมือพัฒนาด้วย yum ล้างหน้าจอและตรวจสอบสถานะการติดตั้ง
# install yarn 
install_yarn() { 
  echo "Installing yarn" 
  sudo npm install -g yarn 
  clear 
  check_status "yarn installation" 
}                                      ฟังก์ชันนี้ติดตั้ง Yarn แบบ global โดยใช้ npm ล้างหน้าจอและตรวจสอบสถานะการติดตั้ง
# Clone project from github 
clone_repo() { 
  echo "Cloning the repository..." 
  git clone https://github.com/Phurinat-Musikanon-6509650658/CS360foodadvisor.git 
  clear 
  check_status "Cloning git repository" 
}                                      ฟังก์ชันนี้ทำการโคลนที่เก็บข้อมูลจาก GitHub ล้างหน้าจอและตรวจสอบว่าการโคลนสำเร็จหรือไม่
install_nvm() { 
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash 
  export NVM_DIR="$HOME/.nvm" 
  [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"  # This loads nvm 
  [ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion"  # This loads 
nvm bash_completion 
  nvm install 16 
  nvm use 16 
  clear 
}                                      ฟังก์ชันนี้ติดตั้ง NVM (Node Version Manager) ตั้งค่าสภาพแวดล้อมสำหรับ NVM ติดตั้ง Node.js เวอร์ชัน 16 เปลี่ยนไปใช้เวอร์ชันนั้นและล้างหน้าจอ
install_node                           {
install_git 
install_npm 
install_devtool                        บรรทัดเหล่านี้เรียกฟังก์ชันที่กำหนดไว้ก่อนหน้าเพื่อติดตั้ง Node.js, Git, npm, เครื่องมือพัฒนา, Yarn และโคลนที่เก็บข้อมูล
install_yarn 
clone_repo                             }
cd CS360foodadvisor                    {บรรทัดเหล่านี้เปลี่ยนไดเรกทอรีปัจจุบันไปยัง CS360foodadvisor และจากนั้นไปยังไดเรกทอรีย่อย api
cd api                                 }
install_nvm                            {
yarn 
clear 
yarn seed                              ฟังก์ชันนี้ติดตั้ง NVM อีกครั้ง รัน yarn เพื่อติดตั้ง dependencies ของโปรเจกต์ ล้างหน้าจอ รัน yarn seed เพื่อเติมข้อมูลในฐานข้อมูล (ตามปกติ) ล้างหน้าจออีกครั้ง และสุดท้ายรัน yarn develop เพื่อเริ่มเซิร์ฟเวอร์สำหรับพัฒนา
clear 
yarn develop                           }