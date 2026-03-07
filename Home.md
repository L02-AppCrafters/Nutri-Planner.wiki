# Nutri-Planner Wiki

---

## Mục lục (Table of Contents)
1. [Project Overview](#1-project-overview)
2. [Market Research](#2-market-research)
3. [Business Canvas](#3-business-canvas)
4. [MVP Features](#4-mvp-features)
5. [User Flows](#5-user-flows)

---

## 1. Project Overview

- **Project Name:** Nutri-Planner.
- **Slogan:** "Tự động hóa ghi chép - Tối ưu hóa cho ẩm thực Việt."
- **Purpose and Goals:** Dự án được xây dựng nhằm giải quyết rào cản lớn nhất trong việc quản lý cân nặng và dinh dưỡng tại Việt Nam: sự mệt mỏi, thiếu chính xác và tốn thời gian khi phải nhập liệu thủ công từng món ăn. Ứng dụng hoạt động như một giải pháp phần mềm trung gian thông minh, loại bỏ các thao tác gõ phím truyền thống bằng cách tích hợp trực tiếp các API nhận diện hình ảnh. Mục đích cốt lõi của phần mềm là tự động hóa quá trình thu thập, phân tích và lưu trữ dữ liệu dinh dưỡng các món ăn bản địa, qua đó giúp người dùng duy trì kỷ luật theo dõi sức khỏe dài hạn một cách liền mạch và ít rào cản nhất.

---

## 2. Market Research

Để xây dựng một ứng dụng cạnh tranh, nhóm đã phân tích 5 ứng dụng quản lý dinh dưỡng phổ biến nhất hiện nay đối với người dùng Việt Nam, bao gồm cả các sản phẩm toàn cầu và nội địa:

**MyFitnessPal:** Dẫn đầu thị trường toàn cầu với cơ sở dữ liệu thực phẩm khổng lồ và cộng đồng lớn. Ứng dụng cho phép quét mã vạch và kết nối với nhiều thiết bị đeo thông minh. Tuy nhiên, dữ liệu món ăn Việt Nam chủ yếu do cộng đồng tự đóng góp nên thường thiếu tính đồng nhất và sai lệch về lượng calo.

![myfitnesspal.png](https://github.com/L02-AppCrafters/.github/blob/main/images/myfitnesspal.png)

**Eatsy:** Ứng dụng phát triển bởi người Việt, sở hữu cơ sở dữ liệu món ăn bản địa phong phú và chính xác cao (từ phở, bún bò đến các loại chè). Giao diện thân thiện với người dùng trong nước nhưng tính năng tự động hóa (như AI nhận diện hình ảnh) chưa thực sự mạnh mẽ.

![eatsy.png](https://github.com/L02-AppCrafters/.github/blob/main/images/eatsy.png)

**Lose It!**: Nổi bật với tính năng nhận diện món ăn qua hình ảnh (Snap It) khá thông minh và giao diện trực quan. Nhược điểm lớn nhất là ứng dụng tập trung vào thị trường Âu Mỹ, dẫn đến việc nhận diện và tính toán calo cho ẩm thực Việt Nam cực kỳ kém.

**FatSecret:** Cung cấp hoàn toàn miễn phí các tính năng theo dõi cốt lõi (nhật ký ăn uống, biểu đồ cân nặng) mà các ứng dụng khác thường thu phí. Ứng dụng có hỗ trợ tiếng Việt khá tốt nhưng thiếu vắng hoàn toàn công nghệ AI tự động hóa trong việc ghi nhận bữa ăn.

**YAZIO:** Giao diện hiện đại, tập trung mạnh vào các chế độ ăn kiêng cụ thể như nhịn ăn gián đoạn (Intermittent Fasting). Tương tự các app ngoại khác, cơ sở dữ liệu món ăn Việt Nam của YAZIO rất hạn chế và tính năng quét thực phẩm tự động chưa tối ưu cho bao bì nội địa.

Bảng so sánh các sản phẩm hiện có:

| **Tên ứng dụng**                  | **MyFitnessPal**                                                   | **Eatsy**                                                          | **Lose It!**                                                  | **FatSecret**                                                                    | **YAZIO**                                                      |
|-----------------------------------|--------------------------------------------------------------------|--------------------------------------------------------------------|---------------------------------------------------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------|
| **Cơ sở dữ liệu món Việt**        | Trung bình                                                         | Rất tốt                                                            | Hạn chế                                                       | Tốt                                                                              | Rất hạn chế                                                    |
| **Tính năng Tự động/AI**          | Quét mã vạch tốt, nhận diện ảnh ở mức cơ bản                       | Quét mã vạch, chưa có AI nhận diện ảnh sâu                         | AI nhận diện ảnh (Snap It) hoạt động mượt mà                  | Chỉ hỗ trợ quét mã vạch thủ công                                                 | Không có AI nhận diện hình ảnh                                 |
| **Điểm mạnh cốt lõi**             | Hệ sinh thái lớn, kết nối nhiều thiết bị                           | Thuần Việt, dữ liệu bản địa hóa cực tốt                            | Trải nghiệm người dùng (UX) xuất sắc                          | Miễn phí 100% các tính năng cơ bản                                               | Hỗ trợ nhịn ăn gián đoạn chuyên sâu                            |
| **Nhược điểm đối với người Việt** | Dữ liệu món ăn đường phố/nấu tại nhà của Việt Nam thiếu chuẩn xác. | Thiếu các tính năng tự động hóa thông minh, ít tích hợp phần cứng. | Gần như không nhận diện đúng các món ăn đặc thù của Việt Nam. | Không có công nghệ nhận diện tự động, thao tác nhập liệu thủ công tốn thời gian. | Rào cản ngôn ngữ, thiếu hụt nghiêm trọng dữ liệu ẩm thực Việt. |

> **Insights & Opportunities:** Các app trên thị trường đều hiện nay còn thiếu cơ sở dữ liệu về ẩm thực Việt Nam và bắt người dùng phải nhập liệu thủ công rất mất thời gian. Rào cản về thao tác nhập liệu khiến người dùng rất dễ nản lòng và bỏ cuộc sau 1-2 tuần vì phải gõ tìm kiếm từng món ăn. Ngoài ra, các app ngoại thường gợi ý thực đơn với các nguyên liệu khó tìm hoặc đắt đỏ tại Việt Nam (như măng tây, cá hồi, quả bơ). Nutri-planner ra đời để lấp đầy khoảng trống này bằng công nghệ AI Scan tiện lợi.

---

## 3. Business Canvas

Business Canvas được trình bày trong hình sau:

![business-canvas](https://github.com/L02-AppCrafters/.github/blob/main/images/business-canvas.png)

---

## 4. MVP Features

Impact-Effort Matrix được trình bày trong hình sau:

![impact-effort-matrix](https://github.com/L02-AppCrafters/.github/blob/main/images/impact-effort-matrix.png)

- Quick Wins: Việc xây dựng các thành phần giao diện (UI components) thu thập thông tin và hiện thực các công thức toán tính toán yêu cầu chi phí và nỗ lực lập trình thấp. Tuy nhiên, giá trị mang lại cao vì nó định hình toàn bộ luồng nghiệp vụ (Business Logic) và thiết lập mục tiêu cá nhân hóa cho từng tài khoản.
- Major Projects: Việc Tích hợp API nhận diện yêu cầu kỹ thuật xử lý bất đồng bộ (asynchronous processing), quản lý lỗi mạng (error handling) và cấu trúc lại các tệp JSON phức tạp. Đây là tính năng cốt lõi tạo ra lợi thế cạnh tranh, xứng đáng để đầu tư tối đa thời gian. Khi phát triển Biểu đồ theo dõi lượng calo nạp vào so với mục tiêu, việc render một biểu đồ động đòi hỏi nỗ lực nhiều, phải xử lý liên kết dữ liệu thời gian thực (real-time data binding), đảm bảo hiệu năng của luồng giao diện (UI thread) khi người dùng thao tác trượt, thu phóng, hoặc chuyển đổi ngữ cảnh dữ liệu giữa các ngày và tuần.
- Fill-ins: Việc Chỉnh sửa thủ công dữ liệu bữa ăn chỉ yêu cầu các thao tác CRUD (Create, Read, Update, Delete) cơ bản trên cơ sở dữ liệu nội bộ.
- Time Wasters: Việc xây dựng một cộng đồng người dùng thu nhỏ đòi hỏi kiến trúc cơ sở dữ liệu phức tạp, back-end mạnh và cần quản lý nội dung (kiểm duyệt).

---

## 5. User Flows

User flow cho tính năng Tích hợp API nhận diện món ăn được trình bày trong hình sau:

![user-flow-calorie-tracking-chart.png](https://github.com/L02-AppCrafters/.github/blob/main/images/user-flow-calorie-tracking-chart.png)

User flow cho tính năng Biểu đồ theo dõi lượng Calo được trình bày trong hình sau:

![user-flow-integrating-food-recognition-api.png](https://github.com/L02-AppCrafters/.github/blob/main/images/user-flow-integrating-food-recognition-api.png)

