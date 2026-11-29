Psychiatry Hub — ติดตั้งเป็นแอปบนมือถือ
1) อัปโหลดทั้งโฟลเดอร์นี้ขึ้นโฮสต์ที่เป็น HTTPS เช่น GitHub Pages, Netlify (ลากโฟลเดอร์ไปวางที่ app.netlify.com/drop) หรือ Cloudflare Pages
2) เปิดลิงก์บนมือถือ
   - Android (Chrome/Brave): กดปุ่ม "ติดตั้งแอป" มุมขวาล่าง หรือเมนู ⋮ > ติดตั้งแอป
   - iPhone (Safari): ปุ่มแชร์ > เพิ่มไปยังหน้าจอโฮม
ต้องเป็น HTTPS (หรือ localhost) ไม่เช่นนั้นจะติดตั้งไม่ได้ และ service worker ไม่ทำงาน
อัปเดตเนื้อหา: แก้ index.html แล้วเพิ่มเลขเวอร์ชัน V ใน sw.js (เช่น ph-v2)
