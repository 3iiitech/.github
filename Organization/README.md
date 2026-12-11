# 🏢 3iiitech_Organization (Innovative-Intellect-Insight Company)

> **Modular Core Business Platform for Seamless Integration**
> แพลตฟอร์มแกนกลางธุรกิจแบบแยกโมดูล (Modular) สำหรับเชื่อมต่อแอปพลิเคชันของบริษัท ผู้ให้บริการภายนอก และระบบหลังบ้าน เข้าด้วยกันผ่าน API และ Integration ที่ขยายต่อได้

## 🎯 ภาพรวมองค์กร (Organization Overview)
เราพัฒนาระบบนิเวศน์ทางเทคโนโลยี (Tech Ecosystem) ที่มี **Business Core Platform (BCP)** เป็นศูนย์กลางในการจัดการ Business Logic หลัก ทำหน้าที่เป็นทั้ง API Gateway และ Data Hub ให้กับทุกบริการ 

Organization นี้ถูกจัดโครงสร้างให้รองรับการขยายตัวในอนาคต ทั้งการพัฒนาแอปพลิเคชันภายใน (First-party Apps) การทำระบบสำหรับพาร์ทเนอร์ (Partner Apps) และการเปิดให้บุคคลที่สาม (Third-party Integrations) เข้ามาเชื่อมต่อบริการ

---

## 🏗️ สถาปัตยกรรมและโครงสร้าง Repositories

เพื่อให้ง่ายต่อการ Maintain และการทำงานของทีมที่แยกตามหน้าที่ (Domain-driven) Repositories ทั้งหมดจะถูกจัดกลุ่มตามบทบาทหน้าที่หลักดังนี้:

### 🧠 1. Core & Platform (ระบบแกนกลาง)
กลุ่ม Repo ที่เป็นหัวใจของระบบ ทุก Repo ในกลุ่มนี้ต้องมีมาตรฐานสูงสุด (High test coverage, strict review)
*   `business-core-platform`: ระบบแกนกลางหลัก (Backend) เก็บ Business Logic, API Gateway, และระบบ Authentication/Authorization (Identity Provider)
*   `shared-models-and-protos`: รวม Data Contracts, API Schemas, หรือ Protocol Buffers ที่ใช้ร่วมกันระหว่าง Core และ Client
*   `infrastructure-as-code`: โค้ดสำหรับจัดการ Cloud Infrastructure (CI/CD, Terraform, Docker/K8s configs)

### 📱 2. Client Applications (แอปพลิเคชันภายใน)
กลุ่ม Repo สำหรับ UI/UX ที่ผู้ใช้งานภายในหรือบริษัทในเครือใช้งาน
*   `web-app-frontend`: ระบบ Web Application หลัก
*   `erp-connector`: ระบบ/ตัวเชื่อมต่อสำหรับดึงข้อมูลจาก ERP หลังบ้านมาซิงค์กับ Core Platform
*   `internal-mobile-apps`: รวมแอปพลิเคชันมือถือ (Flutter) สำหรับพนักงานหรือการใช้งานภายใน

### 🔌 3. Integration & SDKs (สำหรับพาร์ทเนอร์และบุคคลที่สาม)
*(กลุ่มนี้จะเริ่มมีบทบาทสำคัญในอนาคต)*
*   `partner-portal`: ระบบหลังบ้านสำหรับให้พาร์ทเนอร์เข้ามาจัดการ API Keys, ดู Usage stats
*   `public-sdk-*`: SDK (เช่น Flutter, Node.js, Python) สำหรับให้บุคคลที่สามดึงไปใช้เชื่อมต่อกับ Core Platform ได้ง่ายขึ้น
*   `api-documentation`: ศูนย์รวมเอกสาร OpenAPI/Swagger และคู่มือการเชื่อมต่อ (Developer Portal)

### 🛠️ 4. Tools & Shared Libraries (เครื่องมือและไลบรารี)
กลุ่ม Repo สำหรับเครื่องมือที่ใช้ร่วมกันทั้งบริษัท
*   `maintenance-tools-workspace`: Monorepo ที่รวม Flutter/Dart Packages, Custom Linter, Shared UI Components, และ Connectors ต่างๆ (เช่น Analytics, Storage, Network) เพื่อให้แอปอื่นๆ ดึงไปใช้ผ่าน Git หรือ Path Dependency

---

## 🚀 เริ่มต้นการทำงาน (Getting Started)

### สำหรับนักพัฒนาในทีม (Internal Developers)
1. **อ่านสถาปัตยกรรม:** ศึกษาโครงสร้างระบบโดยรวมได้ที่ Wiki ของ `business-core-platform`
2. **Environment Setup:** ปรึกษา DevOps หรือดูคู่มือการตั้งค่า Local Environment ได้ที่ Repo `infrastructure-as-code`
3. **การเข้าถึงสิทธิ์:** ตรวจสอบสิทธิ์ (Access Rights) ของคุณกับทีม Lead ก่อนทำการ Clone Repo ที่เป็น Private
4. **มาตรฐานโค้ด:** ทุก Repo จะต้องผ่าน CI/CD pipeline (Linting, Testing, Security Scan) ก่อนทำการ Merge

### สำหรับพาร์ทเนอร์และนักพัฒนาภายนอก (Partners & Third-party)
*(Coming Soon)*
เรากำลังพัฒนา Developer Portal เพื่อให้คุณสามารถเข้าถึง:
* API Documentation (OpenAPI Specs)
* Sandbox Environment สำหรับทดสอบการเชื่อมต่อ
* การขอ API Credentials และจัดการ Webhooks

---

## 🤝 หลักการทำงานร่วมกัน (Contribution Guidelines)
*   **Branching Strategy:** ใช้ Git Flow หรือ Trunk-based development ตามความเหมาะสมของแต่ละ Repo
*   **Commit Convention:** ใช้ [Conventional Commits](https://www.conventionalcommits.org/) (เช่น `feat:`, `fix:`, `chore:`) เพื่อให้ระบบ Automated Changelog ทำงานได้อย่างมีประสิทธิภาพ
*   **Security First:** ห้าม Hardcode Secrets หรือ Credentials ลงใน Code โดยเด็ดขาด ให้ใช้ระบบ Secret Management ของระบบเท่านั้น

---

## 📬 ติดต่อและขอความช่วยเหลือ (Contact & Support)
*   **Internal Support:** ติดต่อทีม Platform Engineering ผ่านช่องทางภายใน (เช่น Nexa, Slack, Teams)
*   **Business Inquiries:** mbsmax.ceo@gmail.com, 3iii@inbox.eu, iiitech@hey.com, golff.mgr@gmail.com , iiitech@outlook.co.th, memmoryskyy@gmail.com
*   **Location:** Bangkok ,Thailand 🇹🇭
