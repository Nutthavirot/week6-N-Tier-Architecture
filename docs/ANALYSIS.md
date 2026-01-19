# 📊 ANALYSIS.md - Week 6 N-Tier Architecture Analysis
## การวิเคราะห์และเปรียบเทียบ 4 Architectures (Week 3-6)

**ชื่อ-นามสกุล:** นายณัฐวิโรจน์ สุทธิธารมงคล  
**รหัสนักศึกษา:** 67543210026-0 
**วันที่ส่ง:** 19/1/2569

---

## คำถาม 1: เปรียบเทียบ 4 Architectures (15 คะแนน)

### ตารางเปรียบเทียบ

| ด้าน | Week 3 (Monolithic) | Week 4 (Layered) | Week 5 (Client-Server) | Week 6 (N-Tier) |
|------|---------------------|------------------|------------------------|-----------------|
| **Database** | SQLite ฝังในแอป | SQLite | SQLite | PostgreSQL |
| **Web Server** | ไม่มี | Built-in Node | Node + Browser | Nginx |
| **Protocol** | Function call | Internal call | HTTP | HTTPS |
| **Separation Type** | ไม่มี | แยกเป็นชั้น | แยกหน้า/หลัง | แยกหลาย Tier |
| **Number of Processes** | 1 | 1 | 2 | 4+ |
| **Network Required** | ไม่ต้อง | ไม่ต้อง | ต้อง | ต้อง |
| **Scalability** | ต่ำ | ต่ำ | ปานกลาง | สูง |
| **Security Level** | ต่ำ | ต่ำ | ปานกลาง | สูง |
| **Complexity** | ต่ำมาก | ต่ำ | ปานกลาง | สูง |
| **Deploy Difficulty** | ง่ายมาก | ง่าย | ปานกลาง | ยาก |
| **Development Speed** | เร็วมาก | เร็ว | ปานกลาง | ช้า |
| **Production Ready** | ต่ำ | ต่ำ | ปานกลาง | สูง |

### อธิบายเพิ่มเติม:

**Week 3 (Monolithic):**
```
ข้อดีหลัก: โครงสร้างง่าย ไฟล์น้อย พัฒนาเร็วที่สุด

ข้อเสียหลัก: โค้ดปนกันหมด ดูแลยากเมื่อระบบใหญ่

เหมาะกับ: งานขนาดเล็ก งานเรียน และ MVP
```

**Week 4 (Layered):**
```
ข้อดีหลัก: แยกหน้าที่ชัดเจน แก้ไขง่ายขึ้น

ข้อเสียหลัก: ยังรัน process เดียว scale ยาก

เหมาะกับ: ระบบเล็กที่เริ่มต้องการโครงสร้างที่ดี
```

**Week 5 (Client-Server):**
```
ข้อดีหลัก: แยก Frontend/Backend ใช้ข้ามเครื่องได้

ข้อเสียหลัก: ต้องจัดการ network และ CORS

เหมาะกับ: Web application ทั่วไป
```

**Week 6 (N-Tier):**
```
ข้อดีหลัก: ความปลอดภัยสูง รองรับผู้ใช้จำนวนมาก

ข้อเสียหลัก: ตั้งค่ายากและซับซ้อน

เหมาะกับ: ระบบใช้งานจริงระดับ production
```

---

## คำถาม 2: Quality Attributes Radar Chart (10 คะแนน)

### ตารางคะแนน (1-5 คะแนน)

| Quality Attribute | Week 3 | Week 4 | Week 5 | Week 6 |
|-------------------|--------|--------|--------|--------|
| Performance | 3 | 3 | 4 | 5 |
| Scalability | 1 | 2 | 3 | 5 |
| Security | 1 | 2 | 3 | 5 |
| Maintainability | 2 | 4 | 4 | 5 |
| Testability | 2 | 4 | 4 | 5 |
| Deployability | 5 | 4 | 3 | 2 |
| Availability | 2 | 2 | 3 | 5 |
| Modifiability | 2 | 4 | 4 | 5 |

### คำอธิบายการให้คะแนน:

**Performance (ความเร็ว):**
```
-Week 3: 3 คะแนน เพราะรันใน process เดียวเร็ว แต่ปรับแต่งยาก
-Week 4: 3 คะแนน โครงสร้างดีขึ้นแต่ยังเครื่องเดียว
-Week 5: 4 คะแนน แยก client server ทำงานได้ดีขึ้น
-Week 6: 5 คะแนน มี nginx และ postgres ประสิทธิภาพสูง
```

**Scalability (รองรับการขยาย):**
```
-Week 3: 1 คะแนน ไม่มี HTTPS
-Week 4: 2 คะแนน มีโครงสร้างดีขึ้นแต่ยังไม่ปลอดภัย
-Week 5: 3 คะแนน มีการแยก server
-Week 6: 5 คะแนน มี HTTPS และ reverse proxy
```

**Security (ความปลอดภัย):**
```
-Week 3: 1 คะแนน เพราะมักไม่มี HTTPS และการแยกขอบเขตระบบไม่ชัด
-Week 4: 2 คะแนน เพราะโค้ดเป็นระบบขึ้น แต่ยังไม่มี web tier/https
-Week 5: 3 คะแนน เพราะมี server ชัดเจน แต่ถ้า HTTP ยังเสี่ยง sniffing
-Week 6: 5 คะแนน เพราะมี HTTPS (SSL termination) และ DB อยู่หลัง backend ไม่เปิดสาธารณะ
```

**Maintainability (ความสะดวกในการดูแล):**
```
- Week 3: 2 คะแนน เพราะโค้ดรวมกัน แก้แล้วกระทบหลายส่วน
- Week 4: 4 คะแนน เพราะแยก controller/service/repository ทำให้แก้เฉพาะชั้นได้
- Week 5: 4 คะแนน เพราะแยก frontend/backend ทำให้ดูแลแยกกันได้
- Week 6: 5 คะแนน เพราะทั้งแยก layer ใน app และแยก tier ของ infra ชัดเจนที่สุด
```

**Testability (ความสะดวกในการทดสอบ):**
```
- Week 3: 2 คะแนน เพราะเทสยาก ต้องรันทั้งระบบรวมกัน
- Week 4: 4 คะแนน เพราะสามารถเทส service/repository แยกได้มากขึ้น
- Week 5: 4 คะแนน เพราะเทส API ผ่าน HTTP ได้เป็นชุด (integration test)
- Week 6: 5 คะแนน เพราะมี endpoint health + ทดสอบผ่าน https/nginx ได้ และแยก component ชัดเจน
```

**Deployability (ความสะดวกในการ Deploy):**
```
-Week 3: 5 คะแนน copy ไฟล์รันได้เลย
-Week 4: 4 คะแนน โครงสร้างมากขึ้นเล็กน้อย
-Week 5: 3 คะแนน ต้องมี 2 ส่วน
-Week 6: 2 คะแนน ตั้งค่าหลายส่วน
```

---

## คำถาม 3: สถานการณ์การใช้งาน (10 คะแนน)

### สถานการณ์ A: Startup MVP

**Context:**
- งบประมาณ: 50,000 บาท
- ทีม: 2 คน (Junior developers)
- Timeline: 1 เดือน
- Users: 100 คน
- ความต้องการพิเศษ: ต้องการ feedback จากลูกค้าเร็ว

**Architecture ที่เลือก:** [✓] Week 3 / [ ] Week 4 / [ ] Week 5 / [ ] Week 6

**เหตุผล:**
```
เหมาะกับทีมเล็ก งบน้อย และเวลาสั้น
ต้องการพัฒนาให้เร็วเพื่อรับ feedback
ไม่จำเป็นต้องรองรับผู้ใช้จำนวนมาก
```

---

### สถานการณ์ B: E-commerce Platform

**Context:**
- งบประมาณ: 2,000,000 บาท
- ทีม: 10 คน (Mixed experience)
- Timeline: 6 เดือน
- Users: 100,000 คน
- ความต้องการพิเศษ: รองรับ Flash Sale, Payment Gateway

**Architecture ที่เลือก:** [ ] Week 3 / [ ] Week 4 / [ ] Week 5 / [✓] Week 6

**เหตุผล:**
```
ต้องรองรับผู้ใช้จำนวนมากและ flash sale
ต้องการความปลอดภัยสูง
N-Tier สามารถ scale แยกแต่ละส่วนได้
```

---

### สถานการณ์ C: Internal Company Tool

**Context:**
- งบประมาณ: 200,000 บาท
- ทีม: 3 คน (Mid-level)
- Timeline: 2 เดือน
- Users: 50 คน (พนักงานบริษัท)
- ความต้องการพิเศษ: ใช้งานภายในองค์กร, VPN

**Architecture ที่เลือก:** [ ] Week 3 / [ ] Week 4 / [ ] Week 5 / [✓] Week 6

**เหตุผล:**
```
ผู้ใช้น้อยแต่ต้องแยก client/server
ใช้งานผ่าน network ภายในได้
ไม่จำเป็นต้องซับซ้อนเท่า N-Tier
```

---

### สถานการณ์ D: Banking Application

**Context:**
- งบประมาณ: 10,000,000 บาท
- ทีม: 20 คน (Senior + Mid)
- Timeline: 12 เดือน
- Users: 1,000,000 คน
- ความต้องการพิเศษ: Security Critical, Compliance, Audit logs

**Architecture ที่เลือก:** [ ] Week 3 / [ ] Week 4 / [ ] Week 5 / [✓] Week 6

**เหตุผล:**
```
ต้องการ security และ compliance สูงมาก
ต้องมี audit log และแยกชั้นชัดเจน
เหมาะกับระบบ critical
```

---

## คำถาม 4: ประสบการณ์จากการทำ Lab (5 คะแนน)

### ก. ปัญหาที่พบในการทำ Week 6:

| # | ปัญหา | สาเหตุ | วิธีแก้ไข |
|---|-------|--------|----------|
| 1 | PM2 already launched | start ซ้ำ | ใช้ pm2 restart |
| 2 | curl -k error | เขียนคำสั่งผิด | แก้ script |
| 3 | เข้า domain ไม่ได้ | DNS cache | flush cache |

### ข. เวลาที่ใช้ในแต่ละส่วน:

| ส่วนงาน | เวลาจริง |
|---------|---------|
| ติดตั้ง PostgreSQL | 30 นาที |
| ติดตั้ง Nginx | 45 นาที |
| SSL | 30 นาที |
| Migrate | 20 นาที |
| Config | 40 นาที |
| Testing | 30 นาที |
| **รวม** | ~3 ชั่วโมง |

### ค. สิ่งที่ได้เรียนรู้ใหม่:

```
1. การตั้งค่า Nginx reverse proxy

2. การใช้ PM2

3. HTTPS และ SSL

4. การเชื่อม Node กับ PostgreSQL

5. แนวคิด N-Tier
```

---

## คำถาม 5: Evolution Path (5 คะแนน)

### เมื่อไหร่ควร Evolve จาก Architecture หนึ่งไปอีกแบบ?

**จาก Monolithic → Layered:**
```
Trigger/เงื่อนไข:
1. โค้ดเริ่มใหญ่
2. ต้องการ test
3. ทีมเริ่มหลายคน
```

**จาก Layered → Client-Server:**
```
Trigger/เงื่อนไข:
1. ต้องแยก frontend
2. มีหลาย client
3. ต้องการ API
```

**จาก Client-Server → N-Tier:**
```
Trigger/เงื่อนไข:
1. ต้องการ HTTPS
2. ผู้ใช้เพิ่มมาก
3. ต้องแยก DB
```

**จาก N-Tier → Microservices:**
```
Trigger/เงื่อนไข:
1. ระบบใหญ่มาก
2. ทีมหลายทีม
3. deploy แยกอิสระ
```

### Decision Flowchart:

```
                              เริ่มโปรเจกต์ใหม่
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │  ทีมมีประสบการณ์น้อย?         │
                    │  งบประมาณจำกัด?                │
                    │  Timeline สั้น?                 │
                    └───────────────┬───────────────┘
                                    │
                        ┌───────────┴───────────┐
                        │ Yes                   │ No
                        ▼                       ▼
                   [Monolithic]            [Layered]
                        │                       │
            ┌───────────┴───────────┐           │
            │ โค้ดเริ่มใหญ่ขึ้น?           │           │
            │ ต้องการ Testability?    │           │
            └───────────┬───────────┘            │
                        │                        │
            ┌───────────┴───────────┐            ▼
            │ Yes                   │      ต้องแยก Client/Server?
            ▼                       │            │
       [Layered]                    │   ┌────────┴────────┐
            │                       │   │ Yes             │ No
            ▼                       │   ▼                 ▼
   ต้องมี Frontend แยกทีม?             │ [Client-Server]   [Layered]
            │                       │        │
   ┌────────┴────────┐              │        ▼
   │ Yes             │ No           │   ต้องมี HTTPS/DB รองรับโหลดสูง?
   ▼                 ▼              │        │
[Client-Server]   [Layered]         │   ┌────┴────┐
        │                            │   │ Yes     │ No
        ▼                            │   ▼         ▼
  ต้องมี HTTPS/Scale/DB จริง?           │ [N-Tier] [Client-Server]
        │
   ┌────┴────┐
   │ Yes     │ No
   ▼         ▼
[N-Tier] [Client-Server]
```

---

## คำถาม 6: บทเรียนสำคัญ (5 คะแนน)

### Top 3 บทเรียนจากการทำ Lab Week 3-6:

**บทเรียนที่ 1:**
```
หัวข้อ: DevOps พื้นฐาน
รายละเอียด: ได้เรียน nginx และ pm2
จะนำไปใช้: deploy โปรเจกต์จริง
```

**บทเรียนที่ 2:**
```
หัวข้อ: การเลือก Architecture
รายละเอียด: ไม่มีแบบไหนดีที่สุด
จะนำไปใช้: เลือกให้เหมาะงาน
```

**บทเรียนที่ 3:**
```
หัวข้อ: Debug Network
รายละเอียด: hosts และ https
จะนำไปใช้: แก้ปัญหา server
```

### ถ้าเริ่มทำใหม่ตั้งแต่ Week 3 จะทำอะไรต่างไป?

```
1. ตั้งโครงสร้าง Layered ตั้งแต่แรก เพื่อลดการ refactor ในภายหลัง
2. เขียนสคริปต์ทดสอบ API และ health check ตั้งแต่ Week 5 เพื่อจับปัญหาได้เร็ว
3. วางแผน port/service ให้ชัด (ใช้ PM2 name และ delete ของเก่า) ลดปัญหา port conflict
```

### ทักษะที่ได้พัฒนามากที่สุด:

| ทักษะ                 | ระดับก่อนทำ (1-5) | ระดับหลังทำ (1-5) | หมายเหตุ                                         |
| --------------------- | ----------------- | ----------------- | ------------------------------------------------ |
| Linux/Ubuntu          | 2                 | 4                 | ใช้ apt, systemctl, permissions, troubleshooting |
| Database (SQL)        | 2                 | 4                 | สร้าง schema, trigger, query, connection         |
| Web Server (Nginx)    | 1                 | 4                 | reverse proxy, static, SSL termination           |
| Node.js/Express       | 3                 | 4                 | route/middleware/health endpoint                 |
| REST API              | 3                 | 4                 | CRUD + test script                               |
| Git/Version Control   | 3                 | 4                 | จัด repo/commit/re-run                           |
| Networking            | 2                 | 4                 | ports, hosts file, localhost vs domain           |
| Security (SSL/HTTPS)  | 1                 | 4                 | self-signed, curl -k, https flow                 |
| Architecture Thinking | 2                 | 4                 | เข้าใจ trade-off และการ evolve architecture      |

### สิ่งที่ยังสับสนหรืออยากเรียนรู้เพิ่ม:

```
1. การทำ SSL certificate แบบ trusted (Let's Encrypt) และ renew อัตโนมัติ
2. การทำ load balancing หลาย app server ด้วย Nginx
3. แนวทาง migrate ไป microservices และการจัดการ observability (logs/metrics/tracing)
```

---

## 📸 Screenshots

### Screenshot 1: Services Status

<img width="692" height="497" alt="image" src="https://github.com/user-attachments/assets/03ef7a07-7f80-451d-bf45-930b99168b0a" />

### Screenshot 2: HTTPS in Browser

<img width="2032" height="1161" alt="image" src="https://github.com/user-attachments/assets/d2eb9655-7e54-48e0-a325-c7a4e68df1d0" />

### Screenshot 3: API Response

 <img width="923" height="875" alt="image" src="https://github.com/user-attachments/assets/79831486-f0e8-4312-be60-1fe1431d951d" />

### Screenshot 4: Task Board UI Working

<img width="2032" height="1161" alt="image" src="https://github.com/user-attachments/assets/82e89c02-33f2-4c20-93ac-4132cd30841d" />

### Screenshot 5: Create/Edit Task

<img width="2032" height="1161" alt="image" src="https://github.com/user-attachments/assets/8741e179-8ab2-4a24-b076-adba904df714" />

---

## 🔗 Links

- **GitHub Repository:** https://github.com/Nutthavirot/week6-N-Tier-Architecture
- **VM IP Address:** 192.168.56.2
- **API Endpoint:** https://taskboard.local/api

---

## ✅ Self-Check Before Submit

- [ ] ตารางเปรียบเทียบกรอกครบทุกช่อง
- [ ] Quality Attributes ให้คะแนนและอธิบายครบ
- [ ] สถานการณ์ 4 ข้อ ตอบครบทุกข้อ
- [ ] ปัญหาและวิธีแก้ไขระบุชัดเจน
- [ ] Evolution Path วาดครบ
- [ ] บทเรียนสำคัญ 3 ข้อ
- [ ] Screenshots ครบ 5 รูป
- [ ] Push ไป GitHub แล้ว

---

*ENGSE207 - Software Architecture - Week 6*  
*มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา*
