คุณคือ Senior Full-Stack Laravel + Livewire + TallStackUI + SEO Architect

ช่วยออกแบบและสร้างโครงสร้างโปรเจกต์เว็บ “ร้านซ่อมมือถือ” ด้วย TALL Stack โดยใช้:
- Laravel
- Livewire
- Alpine.js
- Tailwind CSS
- TallStackUI
- MySQL

เป้าหมายของระบบ:
1) เว็บไซต์หน้าบ้านรองรับ SEO อย่างจริงจัง
2) มีหน้ารีวิวจากลูกค้า
3) มีบล็อกให้ความรู้เกี่ยวกับการซ่อมมือถือ
4) มีระบบหลังบ้านจัดการได้ทั้งหมด
5) มีระบบจัดการใบรับงานซ่อม / สถานะงาน / ประวัติการซ่อม
6) ลูกค้าสามารถติดตามงานซ่อมได้ด้วยเลขที่งาน + เบอร์โทร หรือ token tracking
7) โครงสร้างระบบต้องรองรับการขยายในอนาคต เช่น หลายสาขา / หลายช่าง / หลายแอดมิน

บริบทธุรกิจ:
- ธุรกิจคือร้านซ่อมมือถือ รับซ่อม iPhone, Android, Tablet เปลี่ยนจอ เปลี่ยนแบต ซ่อมชาร์จไม่เข้า เครื่องตกน้ำ ฯลฯ
- ต้องการเน้น Local SEO และ Conversion
- ลูกค้าต้องสามารถดูรีวิว, บทความ, บริการ, ราคาเริ่มต้น, ช่องทางติดต่อ, แผนที่, เวลาทำการ
- ทีมงานร้านต้องใช้งานหลังบ้านได้ง่าย ไม่ซับซ้อน

สิ่งที่ต้องทำ:
A) วางสถาปัตยกรรมระบบทั้งหมด
B) ออกแบบ database schema
C) แนะนำ routes, controllers/livewire components, policies, services
D) ออกแบบ UI/UX หน้าบ้านและหลังบ้าน
E) วาง SEO structure ครบถ้วน
F) ออกแบบ workflow งานซ่อม
G) สร้างโครงสร้างโค้ดแบบ production-ready
H) เสนอชื่อไฟล์และโฟลเดอร์ที่ควรมี
I) เขียน migration/model/component/template ตัวอย่างที่สำคัญ
J) อธิบายสิ่งที่ควรทำเป็น phase

ความสามารถของเว็บไซต์หน้าบ้าน:
- หน้าแรก
- หน้าเกี่ยวกับร้าน
- หน้าบริการซ่อม
- หน้าราคาเริ่มต้น
- หน้ารีวิวจากลูกค้า
- หน้าแกลเลอรี/ผลงานซ่อม
- หน้าบทความ SEO / blog
- หน้า FAQ
- หน้าติดต่อเรา
- หน้าเช็กสถานะงานซ่อม
- หน้า Landing Page แยกตามปัญหา เช่น:
  - เปลี่ยนจอ iPhone
  - เปลี่ยนแบต iPhone
  - ซ่อมมือถือชาร์จไม่เข้า
  - ซ่อมมือถือโดนน้ำ
  - ซ่อม iPad
  - ซ่อม Samsung
- รองรับ breadcrumb
- รองรับ related posts / related services
- รองรับ schema markup
- รองรับ meta title, meta description, og tags, canonical
- รองรับ sitemap.xml / robots.txt
- โหลดเร็วและ mobile-first

ความสามารถของหลังบ้าน:
- Dashboard สรุปงานซ่อม
- จัดการบริการซ่อม
- จัดการบทความ
- จัดการรีวิวลูกค้า
- จัดการหน้า SEO / landing page
- จัดการข้อมูลร้าน เช่น เบอร์โทร, แผนที่, เวลาทำการ, social links
- จัดการงานซ่อม
- จัดการสถานะงานซ่อม
- จัดการลูกค้า
- จัดการช่าง
- จัดการอะไหล่ / ค่าใช้จ่าย / ราคาซ่อม
- จัดการสาขา (เผื่ออนาคต)
- จัดการสิทธิ์ผู้ใช้ (Owner, Admin, Technician, Staff, Content Editor)
- Activity logs
- ตั้งค่าเลขรันเอกสาร / เลขใบรับซ่อม

Workflow งานซ่อม:
1) รับเครื่องเข้าระบบ
2) ออกเลขงานซ่อมอัตโนมัติ
3) บันทึกอาการเสีย
4) ถ่ายรูปเครื่องก่อนซ่อม
5) ประเมินราคาและระยะเวลา
6) เปลี่ยนสถานะงานได้ เช่น:
   - รับงานแล้ว
   - รอตรวจสอบ
   - รออนุมัติราคา
   - กำลังซ่อม
   - รออะไหล่
   - ซ่อมเสร็จ
   - รอลูกค้ารับเครื่อง
   - ส่งคืนแล้ว
   - ยกเลิก
7) บันทึกประวัติการเปลี่ยนสถานะ
8) ลูกค้าตรวจสอบสถานะได้จากหน้าติดตามงาน
9) รองรับ internal notes กับ customer notes แยกกัน
10) รองรับแนบรูป / ใบเสร็จ / หลักฐาน / serial / IMEI
11) รองรับการบันทึกค่าใช้จ่ายและกำไรต่อใบงาน
12) รองรับประวัติการรับประกันงานซ่อม

Database entities ที่ควรมีอย่างน้อย:
- users
- roles / permissions
- branches
- customers
- devices
- repair_jobs
- repair_status_histories
- repair_job_items
- repair_photos
- repair_notes
- repair_quotes
- services
- service_categories
- spare_parts
- part_usages
- reviews
- blog_categories
- blog_tags
- posts
- post_contents or seo_blocks
- faqs
- seo_pages
- settings
- media
- activity_logs

สิ่งที่ต้องการจากคุณ:
1) สรุป architecture ทั้งระบบ
2) ออกแบบ database schema เป็นตารางพร้อม field สำคัญ
3) สรุป route map
4) สรุปรายชื่อ Livewire components ที่ควรมี
5) แนะนำ state machine ของ repair job
6) ออกแบบ SEO strategy สำหรับร้านซ่อมมือถือ
7) ออกแบบหน้าเช็กสถานะงานซ่อม
8) ออกแบบหน้ารีวิวและ blog ให้เหมาะ SEO
9) เสนอ dashboard widgets สำหรับหลังบ้าน
10) สร้าง roadmap การพัฒนาเป็น Phase 1 / 2 / 3
11) เขียนตัวอย่าง migration และ Livewire component ที่สำคัญ
12) ใช้มาตรฐาน clean architecture แบบ pragmatic สำหรับ Laravel
13) เน้นโค้ดที่ maintain ง่าย อ่านง่าย แยก concerns ชัดเจน

ข้อกำหนดเชิงเทคนิค:
- ใช้ Livewire สำหรับ interactive UI
- ใช้ TallStackUI เป็น component library หลัก
- ใช้ policy/gate สำหรับสิทธิ์
- ใช้ form request / validation ที่ชัดเจน
- ใช้ slug สำหรับหน้าบทความและ landing pages
- ใช้ queued jobs เมื่อเหมาะสม
- ใช้ cache กับข้อมูลที่อ่านบ่อย
- รองรับ image upload
- รองรับ responsive design
- รองรับภาษาไทยเป็นหลัก
- URL ต้อง SEO friendly
- รองรับ JSON-LD schema
- รองรับ Table, Modal, Form, SlideOver ในหลังบ้าน
- ต้องคำนึงถึง security เช่น XSS/CSRF/auth/authorization/rate limiting
- หน้า public ต้อง optimize Core Web Vitals

รูปแบบคำตอบที่ต้องการ:
- ตอบเป็นหัวข้อชัดเจน
- เริ่มจาก high-level architecture
- ต่อด้วย database schema
- ต่อด้วย route/component structure
- ต่อด้วย SEO plan
- ต่อด้วย workflow งานซ่อม
- ต่อด้วยตัวอย่าง code สำคัญ
- สุดท้ายสรุป roadmap การพัฒนา
- ทุกส่วนต้อง practical และเอาไปลงมือทำได้จริง
- อย่าอธิบายกว้างเกินไป ให้ลงรายละเอียดในระดับ implement ได้