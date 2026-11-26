# Lab L1 · answers.md (TH)

ชื่อ-สกุล: นางสาวนพมาศ ปานเพชร
รหัสนักศึกษา: 67113084
ลิงก์ repo: https://github.com/PlxyNoppamas/lab01_profile.git

## Q1 · เครื่องมือ
คุณเจอปัญหาอะไรใน `flutter doctor` และใช้เครื่องมือหรือหน้าเอกสารทางการใดช่วยแก้? (ถ้าไม่มีปัญหา บอกว่าตรวจบรรทัดไหน และบรรทัดนั้นหมายถึงอะไร)
ตอบ พบปัญหา คือ ในส่วนของ Android toolchain เนื่องจากยังไม่ได้ติดตั้ง Android SDK Command-line Tools ใน Android Studio จีงแก้โดยการ เข้าไปที่ setting ของแอพแล้วทำการติดตั้งจนสำเร็จ


## Q2 · Reload
Likes เป็น 3 อยู่ `r` และ `R` ทำอะไรกับค่านี้ และเพราะอะไร?
 r ไม่ได้ทำอะไรกับค่า Likes เพราะค่า Link ยังเป็น 3 เหมือนเดิม แต่ส่วนที่เราแก้ไข เช่น ข้อความใน AppBar  จะถูกอัปเดต แล้วสั่งให้หน้าจอแสดงผลใหม่ โดยที่ยังเก็บข้อมูลเดิมไว้  
 R เมื่อเรียกใช้ จะรีเซ็ตค่า Linkes กลับไปเป็น 0 เพราะจะเป็นการเริ่มแอปใหม่ตั้งแต่ต้น ทำให้ค่าถูกรีเซ็ต

## Q3 · โค้ดและ Git
ทำไม `_likes++` ต้องอยู่ใน `setState`? เลือก commit ของคุณหนึ่งครั้ง (วางข้อความ commit) แล้วบอกว่าเปลี่ยนอะไร
 เพระา การเขียน _likes++ เฉย ๆ จะเปลี่ยนค่าตัวแปรในหน่วยความจำเท่านั้น แต่ Flutter จะไม่รู้ว่า state เปลี่ยนจึงไม่เรียก build() เพื่อวาดหน้าจอใหม่ การครอบด้วย setState(() => _likes++) เป็นการแจ้ง framework ว่า state เปลี่ยนแล้ว ให้ schedule การ rebuild widget tree เพื่อให้ข้อความ Likes: $_likes แสดงค่าล่าสุด

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | เปิดแอป | title มีรหัส ไอคอน ชื่อ “Likes: 0” | ขึ้น "Lab L1 · 67113084" มีไอคอนคน ชื่อ และ "Likes: 0" อยู่กลางจอ |
| Normal | กด Like หนึ่งครั้ง | “Likes: 1” | ตัวเลขเปลี่ยนจาก 0 เป็น 1 ทันที |
| Boundary | กด Like เร็ว ๆ 20 ครั้ง | “Likes: 20” ไม่มี error | ขึ้น "Likes: 20" ไม่มี error ใน terminal |
| Boundary | หมุนจอเป็นแนวนอน | ยังอยู่กลางจอ ไม่ overflow | ย่อหน้าต่าง Chrome ให้กว้างกว่าสูง เนื้อหายังอยู่กลางจอ ไม่มีแถบเหลือง-ดำ overflow |
| Reload | กด 3 ครั้ง แล้ว r แล้ว R | หลัง r ได้ 3 · หลัง R ได้ 0 | หลังกด r title เปลี่ยนเป็นข้อความใหม่ แต่ Likes ยังเป็น 3 หลังกด R Likes กลับเป็น 0 |
| Failure | ปิด emulator แล้ว `flutter run` | “No supported devices connected.” | ขึ้นข้อความ "No supported devices connected." |

## การใช้ AI
(ใช้ AI ไหม ตัวไหน ใช้ทำอะไร · ไม่ใช้ เขียนว่า “ไม่ใช้”)

--- ใช้ claude.ai

# Lab L1 · answers.md (EN)

Name: 
Student ID: 
Repo link: 

## Q1 · Tools
What problem did `flutter doctor` show, and which tool or official docs page helped you fix it? (No problem: which line did you check, and what does it mean?)


## Q2 · Reload
Likes is 3. What do `r` and `R` do to this value, and why?


## Q3 · Code and Git
Why must `_likes++` be inside `setState`? Pick one of your commits (paste its message) and say what it changed.


## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | open the app | title with ID, icon, name, “Likes: 0” |  |
| Normal | tap Like once | “Likes: 1” |  |
| Boundary | tap Like quickly 20 times | “Likes: 20”, no error |  |
| Boundary | rotate to landscape | still centred, no overflow |  |
| Reload | tap 3 times, then r, then R | after r: 3 · after R: 0 |  |
| Failure | close the emulator, then `flutter run` | “No supported devices connected.” |  |

## AI use
(Did you use AI? Which tool, and for what? If not, write “none”.)
