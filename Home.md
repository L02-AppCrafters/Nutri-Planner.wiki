# Welcome to Nutri-planner Wiki

Chào mừng bạn đến với Wiki chính thức của dự án **Nutri-planner** - Phát triển bởi **L02-AppCrafters**. 
Tài liệu này tổng hợp toàn bộ thông tin quản lý, nghiên cứu và thiết kế của dự án.

---

## 📑 Mục lục (Table of Contents)
1. [Project Overview](#1-project-overview)
2. [Market Research](#2-market-research)
3. [Business Model Canvas](#3-business-model-canvas)
4. [MVP Features](#4-mvp-features)
5. [User Flows](#5-user-flows)

---

## 1. Project Overview

* **Project Name:** Nutri-planner
* **Slogan:** *-Thấu hiểu món Việt, nâng tầm vóc dáng.

-Ăn món Việt, khỏe chuẩn chuyên gia.

-Đam mê ẩm thực - tích cực giảm cân

-Không cần suy nghĩ phải ăn gì - chúng tôi sẽ quyết định cho bạn.

-Khỏe mạnh từ bên trong
" *
* **Purpose and Goals:**
  * Xây dựng ứng dụng di động hỗ trợ người Việt theo dõi dinh dưỡng và quản lý cân nặng tự động.
  * Ứng dụng AI nhận diện hình ảnh món ăn, đặc biệt là các món thuần Việt (Phở, Cơm tấm, Bún bò...), giúp việc nhập liệu nhanh chóng thay vì nhập tay thủ công.
  * Cá nhân hóa TDEE và Macro dựa trên thông số cơ thể riêng biệt.

---

## 2. Market Research

Dưới đây là phân tích và so sánh 5 sản phẩm tương tự đang có trên thị trường:

| Tính năng / App | MyFitnessPal | FatSecret | Yazio | Calo (App Việt) | **Nutri-planner (Our)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Quét ảnh bằng AI** | ❌ (Chỉ quét mã vạch) | ❌ | ❌ | ❌ | ✅ |
| **Database Món Việt** | Ít | Trung bình | Rất ít | Nhiều | **Rất nhiều** |
| **Gợi ý thực đơn** | Trả phí | Không | Trả phí | Có | **Có (Cá nhân hóa)** |
| **Giá cả** | Rất cao | Cao | Cao | Vừa | **Cạnh tranh / Freemium** |

> ** Insights & Opportunities:** Hầu hết các app lớn trên thị trường đều thiếu hụt trầm trọng cơ sở dữ liệu về ẩm thực Việt Nam và bắt người dùng phải nhập liệu thủ công rất mất thời gian. Nutri-planner ra đời để lấp đầy khoảng trống này bằng công nghệ AI Scan tiện lợi.

---

## 3. Business Model Canvas

Dưới đây là mô hình kinh doanh của Nutri-planner, làm nổi bật **Giá trị độc bản (Unique Value Proposition)**:

![Business Canvas](https://github.com/L02-AppCrafters/.github/blob/main/images/Business%20Canvas.png)

* **Unique Value Proposition (UVP):** Cung cấp giải pháp theo dõi calo rảnh tay bằng AI với cơ sở dữ liệu món ăn Việt Nam chuẩn xác nhất, giúp người bận rộn vẫn có thể quản lý vóc dáng hiệu quả.

---

## 4. MVP Features (Tính năng tối thiểu)

Các tính năng cốt lõi được lựa chọn cho phiên bản đầu tiên (MVP) dựa trên Ma trận Tác động - Nỗ lực:

1. **AI Food Scanner:** Chụp ảnh món ăn để tự động nhận diện và tính toán lượng calo/macro.
2. **Personalized TDEE Calculator:** Tính toán chỉ số cơ thể khi người dùng tạo tài khoản.
3. **Vietnamese Food Database:** Kho dữ liệu chuyên sâu về ẩm thực Việt Nam.
4. **Daily Log & Progress Tracking:** Biểu đồ theo dõi lượng calo nạp vào so với mục tiêu.

> 🖼️ *[Chèn hình ảnh sơ đồ Impact-Effort Matrix vào đây]*
> 
> **Lý do lựa chọn:** Đây là những tính năng mang lại "Tác động cao" (High Impact) cho người dùng trong việc giải quyết nỗi đau lười nhập liệu, với mức "Nỗ lực" (Effort) nằm trong khả năng thực hiện của nhóm trong khuôn khổ môn học.

---

## 5. User Flows

Các luồng thao tác cơ bản của người dùng trong hệ thống:

### Flow 1: Đăng ký & Thiết lập hồ sơ sức khỏe
> 🖼️ *[Chèn hình ảnh sơ đồ User Flow 1 vào đây]*

### Flow 2: Ghi nhật ký ăn uống bằng AI Scanner
> 🖼️ *[Chèn hình ảnh sơ đồ User Flow 2 vào đây]*