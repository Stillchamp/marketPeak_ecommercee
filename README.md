# E-commerce platform marketpPeak_ecommerce
# make a directory
mkdir MarketPeak_Ecommerce
then cd MarketPeak_Ecommerce
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 30 29 AM" src="https://github.com/user-attachments/assets/f6bb9765-336d-4df3-bd38-07402b3a5135" />
# did git init to Initialized empty Git repository 
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 31 45 AM" src="https://github.com/user-attachments/assets/de4e00fa-212d-4d68-a12d-2fc7356c3de2" />
# copied the download template to my empty directory created
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 34 54 AM" src="https://github.com/user-attachments/assets/6d47f568-76a7-4177-aaef-c4d9951faff7" />
# my github is already connected before so i did git add .
# and did git commit -m "Initial commit with basic e-commerce site structure"
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 37 34 AM" src="https://github.com/user-attachments/assets/8dcccbdb-c505-42c3-b390-4bf1d30bdfdb" />
# use of git remote add origin https://github.com/Stillchamp/marketPeak_ecommercee.git to push to my created empty repo on github using ssh
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 39 02 AM" src="https://github.com/user-attachments/assets/9fc8f895-2a05-49ac-a449-411d37d2479e" />
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 40 20 AM" src="https://github.com/user-attachments/assets/780b6951-4e2a-4134-93f7-0cf33dc467ca" />
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 4 threads
Compressing objects: 100% (7/7), done.
Writing objects: 100% (7/7), 10.01 KiB | 5.00 MiB/s, done.
Total 7 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/Stillchamp/marketPeak_ecommercee.git
* [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
# created Ec2 instance on AWS and called it marketpeak and using amazon linux AMl i set the security bond and download the key pair named it Market
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 42 01 AM" src="https://github.com/user-attachments/assets/a90bf9d3-83fb-4ac5-a2c8-d484e5793352" />
# i cd into my downloads where my keypair is located 
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 46 36 AM" src="https://github.com/user-attachments/assets/93a70e62-2b5a-4d80-a9b5-c22bc49a15fe" />
# i copied my chmod 400 "Marketpeak.pem" from the ssh client 
# paste the copied chmod to my terminal
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 48 08 AM" src="https://github.com/user-attachments/assets/49161ce3-ffe0-4c59-b7f6-8fe849602be2" />
# then ran ssh -i "Marketpeak.pem" ec2-user@ec2-52-71-136-209.compute-1.amazonaws.com
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 24 31 AM" src="https://github.com/user-attachments/assets/7952d93c-3100-4f88-b586-a0733b080330" />
# was logged in the server
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 25 44 AM" src="https://github.com/user-attachments/assets/bc74b6fb-c068-497d-a42c-4aa838817cc3" />
# use of ssh to connect to my github i create ssh-keygen key pair
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 27 05 AM" src="https://github.com/user-attachments/assets/c8abe4c3-2a55-4d26-bb73-48babac8ac8b" />
# use of cat /home/ec2-user/.ssh/id_rsa.pub to view the created key pair and copied it
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 27 43 AM" src="https://github.com/user-attachments/assets/6b3aa885-7ba3-4b05-9093-a71be26b5608" />
# then head to github to add the key pair generated
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 29 28 AM" src="https://github.com/user-attachments/assets/80e23778-a4b3-4d1e-a6af-1e52c87521dd" />
# i install git version on my server was getting git: command not found and my server got disconnected
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 31 41 AM" src="https://github.com/user-attachments/assets/d4d3d3d1-38d3-4d57-9d33-1e4e300357ca" />
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 32 19 AM" src="https://github.com/user-attachments/assets/e28fb6bc-169d-4f9f-bb83-56d2a8fd7936" />
# check git --version of what i installed then git clone git@github.com:Stillchamp/marketPeak_ecommercee.git
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 33 58 AM" src="https://github.com/user-attachments/assets/142eaaaf-3e38-46db-a764-75d48217f375" />
# use of sudo rm -rf /var/www/html/* to prepare the web directory cp -r ~/marketPeak_ecommercee/* /var/www/html
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 35 47 AM" src="https://github.com/user-attachments/assets/5a447cd9-f13c-40c0-8dc3-b8e57042bcff" />
# did not work i use sudo yum update -y
# sudo yum install httpd -y
# sudo systemctl start httpd
# sudo systemctl enable httpd to enaled apache
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 37 54 AM" src="https://github.com/user-attachments/assets/85aead88-f97f-4b14-ba3c-b8bb0779ba70" />
# after installing i tried sudo chown -R ec2-user:ec2-user /var/www/html  cp -r ~/marketPeak_ecommercee/* /var/www/html again
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 39 11 AM" src="https://github.com/user-attachments/assets/2ca45a8d-2307-439a-817f-543d0b853447" />
# then sudo systemctl reload httpd
# went to ec2 and copy the Public IPv4 address 52.71.136.209 and paste in browser
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 41 56 AM" src="https://github.com/user-attachments/assets/266732e0-617e-4e80-959d-dc1bb87ff211" />
# viewed the web page using this 52.71.136.209 (haha working)
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 22 37 AM" src="https://github.com/user-attachments/assets/5952bdbe-df8b-491e-bbec-62d9129861f3" />
# made edit like developing a new features 
# using git branch and name it development and git checkout to switch to the branch
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 44 40 AM" src="https://github.com/user-attachments/assets/c4074d47-d418-439c-b59f-9efa0b813b01" />
# i made changes using vs-code
# then use of git add . and git commit -m "Add new features"
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 45 56 AM" src="https://github.com/user-attachments/assets/2d56cdae-6351-47fe-922b-b0d3aec5575d" />
# then git push origin development
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 45 56 AM" src="https://github.com/user-attachments/assets/2d56cdae-6351-47fe-922b-b0d3aec5575d" />
# push to the branch git push origin development and pull request so they can review
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 1 59 03 AM" src="https://github.com/user-attachments/assets/c31b6190-8752-4423-b3d6-c5514795907f" />
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 00 04 AM" src="https://github.com/user-attachments/assets/46a24608-6448-4020-bc4a-c7c07b3ed490" />
git checkout main
git merge development
# git push origin main
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 47 58 AM" src="https://github.com/user-attachments/assets/292649dd-bdeb-48cd-bac8-d4943f198862" />
# sudo systemctl reload httpd to reload 
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 50 38 AM" src="https://github.com/user-attachments/assets/e5f15158-5fbd-4d85-a765-777c79f03efc" />
# went to my browser and made reload (haha my changes reflected)
<img width="1280" height="800" alt="Screen Shot 2025-09-02 at 2 51 32 AM" src="https://github.com/user-attachments/assets/3753e88c-5a18-40d8-9226-d5fff23cdd95" />




























 
