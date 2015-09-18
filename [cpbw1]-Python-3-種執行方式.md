[1] **jupyter**: File >> Rename... >> "print1" save >> Y:\notebook\print1.ipynb

#program1
print("hello")

#program2
for i in range(5):
    print(i, "hello")

#program3
for i in range(5):
    print(i, i*"hello")



[2] **SciTE**: 儲存檔案 Y:\tmp\print1.py

for i in range(5):
    print(i, i*"hello")



[3] **cmd.exe**: 執行 python program

Y:\tmp>python print1.py



[4] **github**: 遠端倉儲推送

#step1: 複製 github cpbw1 倉儲網址 HTTPS clone URL
"https://github.com/40123157/cpbw1.git"


#step2: 下載 github 遠端倉儲目錄
Y:\tmp>git clone https://github.com/40123157/cpbw1.git

#step2.1: 新增出近端倉儲目錄
(Y:) >> tmp >> cpbw1


#step3: 複製 2 個檔案到近端倉儲目錄
print1.ipynb
print1.py
(Y:) >> tmp >> cpbw1 >> 貼上


#step4: 推送近端倉儲目錄至遠端

#step4.1: 先到近端倉儲目錄下
Y:\tmp>cd cpbw1


#step4.2: 提交更新倉儲
Y:\tmp\cpbw1>git add -A


#step4.3:  提交訊息紀錄 -m = message(訊息)
Y:\tmp\cpbw1>git commit -m "add two files"

### cmd.exe 系統回應: 輸入 user 資訊 ###
*** Please tell me who you are.
Run
  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"


#step4.4: 輸入 user email 帳戶(信箱)
Y:\tmp\cpbw1>git config --global user.email "40123157@nfu.edu.tw"

###(Y:) >> home >> .gitconfig內容###
[user]
    email = 40123157@gm.nfu.edu.tw


#step4.5: 輸入 user.name 名字(學號)
Y:\tmp\cpbw1>git config --global user.name "40123157"

###(Y:) >> home >> .gitconfig內容###
[user]
    email = 40123157@gm.nfu.edu.tw
    name = 40123157


#step4.6: 再次提交版次訊息紀錄
Y:\tmp\cpbw1>git commit -m "add two files"

### cmd.exe 系統回應: 版次編號及新增檔案 ###
[master aa6697e] add two files
 2 files changed, 115 insertions(+)
 create mode 100644 print1.ipynb
 create mode 100644 print1.py


#step4.7: 推送至遠端
Y:\tmp\cpbw1>git push

### cmd.exe 系統回應: 輸入帳密 ###
Username: 學校信箱
Password: github密碼


#step4.8: 更新遠端倉儲目錄github\學號\cpbw1內容完成



**附錄**:
[1] C:\Windows\system32\cmd.exe 指令說明:
dir      查詢指令
cd       更換目錄
cd ..    回上一層
上鍵     往回跳
下鍵     往下跳 