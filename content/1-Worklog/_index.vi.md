---
title: "Nhật ký thực tập"
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

### Giới thiệu

Trong quá trình tham gia chương trình **First Cloud AI Journey (FCAJ)**,
tôi có cơ hội tìm hiểu các công nghệ liên quan đến Điện toán đám mây
(Cloud Computing), Amazon Web Services (AWS) và Trí tuệ nhân tạo
(Artificial Intelligence -- AI), đồng thời vận dụng những kiến thức này
vào một dự án thực tế.

Chương trình thực tập giúp tôi củng cố kiến thức chuyên môn, phát triển
khả năng tự học, nghiên cứu và giải quyết vấn đề, cũng như làm quen với
các công nghệ và quy trình làm việc trong lĩnh vực phát triển phần mềm.

Giai đoạn đầu tập trung vào kiến thức nền tảng về AWS và Generative AI.
Giai đoạn tiếp theo tập trung nghiên cứu, thiết kế và phát triển dự án
**Driver Drowsiness & Distraction Detection** -- hệ thống giám sát tài
xế dựa trên Computer Vision và xử lý AI cục bộ.

Nhật ký thực tập được chia thành **10 tuần**, ghi lại các hoạt động học
tập, nhiệm vụ thực hiện và tiến độ dự án từ ngày 21/09 đến ngày
27/11/2026.

### Tổng quan Worklog theo tuần

#### Giai đoạn 1: Nghiên cứu và tìm hiểu công nghệ AWS

**Tuần 1 (21/09--25/09/2026):** [Giới thiệu về Điện toán đám mây và
Amazon Web Services (AWS)](1.1-week1/)

-   Làm quen với chương trình thực tập First Cloud AI Journey.
-   Tìm hiểu Cloud Computing và các mô hình dịch vụ IaaS, PaaS, SaaS.
-   Nghiên cứu hạ tầng toàn cầu AWS và mô hình Shared Responsibility
    Model.
-   Làm quen với AWS Management Console.

**Tuần 2 (28/09--02/10/2026):** [AWS Networking & Security](1.2-week2/)

-   Tìm hiểu Amazon VPC, Subnet và Route Table.
-   Nghiên cứu Internet Gateway, Security Group và Network ACL.
-   Tìm hiểu AWS Identity and Access Management (IAM).
-   Nghiên cứu các nguyên tắc bảo mật và quản lý quyền truy cập.

**Tuần 3 (05/10--09/10/2026):** [AWS Storage & Database](1.3-week3/)

-   Tìm hiểu Amazon S3, Amazon EBS và Amazon EFS.
-   Phân biệt Object Storage, Block Storage và File Storage.
-   Khám phá Amazon RDS và Amazon DynamoDB.
-   Nghiên cứu bảo mật dữ liệu, sao lưu và các phương pháp quản lý dữ
    liệu.

**Tuần 4 (12/10--16/10/2026):** [AWS Serverless & Application
Deployment](1.4-week4/)

-   Tìm hiểu kiến trúc Serverless Computing.
-   Khám phá AWS Lambda và Amazon API Gateway.
-   Nghiên cứu Amazon CloudWatch và các phương pháp giám sát ứng dụng.
-   Tìm hiểu quy trình thiết kế và triển khai ứng dụng Serverless.

**Tuần 5 (19/10--23/10/2026):** [Generative AI on AWS](1.5-week5/)

-   Tìm hiểu Generative AI, Large Language Models và Foundation Models.
-   Nghiên cứu Amazon Bedrock và Prompt Engineering.
-   Tìm hiểu Retrieval-Augmented Generation (RAG) và Knowledge Bases.
-   Khám phá AI Agents và Agentic AI.
-   Nghiên cứu các phương pháp đánh giá và triển khai ứng dụng
    Generative AI.

#### Giai đoạn 2: Nghiên cứu và phát triển hệ thống giám sát tài xế

**Tuần 6 (26/10--30/10/2026):** [Nghiên cứu dự án và xác định yêu cầu hệ
thống](1.6-week6/)

-   Nghiên cứu bài toán giám sát tài xế và xác định các dấu hiệu có thể
    liên quan đến tình trạng buồn ngủ hoặc mất tập trung.
-   Tìm hiểu các phương pháp Computer Vision và đặc trưng khuôn mặt như
    trạng thái mắt, chớp mắt, ngáp, tư thế đầu và hướng nhìn.
-   Nghiên cứu Facial Landmarks và các chỉ số liên quan như Eye Aspect
    Ratio (EAR), Mouth Aspect Ratio (MAR).
-   Xác định phạm vi ban đầu, yêu cầu chức năng, yêu cầu phi chức năng,
    dữ liệu đầu vào, đầu ra và tiêu chí đánh giá hệ thống.

**Tuần 7 (02/11--06/11/2026):** [Phân tích hệ thống và thiết kế kiến
trúc](1.7-week7/)

-   Phân tích yêu cầu dự án và xác định nhiệm vụ của các thành phần Edge
    AI, Backend và Frontend.
-   Thiết kế luồng xử lý cục bộ từ thu nhận hình ảnh webcam, trích xuất
    đặc trưng khuôn mặt đến phân tích trạng thái và xử lý sự kiện.
-   So sánh phương án xử lý local với mô hình Edge--Cloud và xác định
    local là hướng triển khai của dự án.
-   Xác định ranh giới giữa các thành phần, luồng dữ liệu, yêu cầu giao
    tiếp và quy trình cảnh báo dự kiến.
-   Ghi nhận các dịch vụ AWS trong phần nghiên cứu kiến trúc Cloud,
    không xem đây là những thành phần đã triển khai trong phiên bản
    local.

**Tuần 8 (09/11--13/11/2026):** [Phát triển pipeline Edge AI và nghiên
cứu mô hình](1.8-week8/)

-   Chuẩn bị và kiểm tra môi trường Python cùng các thư viện phục vụ xử
    lý Computer Vision và AI.
-   Xây dựng và kiểm thử pipeline thu nhận webcam, xử lý video bằng
    OpenCV và MediaPipe.
-   Trích xuất và phân tích các đặc trưng khuôn mặt như EAR, MAR, tư thế
    đầu và thông tin liên quan đến hướng nhìn.
-   Nghiên cứu và thử nghiệm các mô hình pretrained phục vụ phân loại
    trạng thái mắt và nhận diện đối tượng liên quan đến tài xế.
-   Kiểm tra quá trình tải mô hình, kết quả inference, chất lượng đặc
    trưng và giới hạn phần cứng.

**Tuần 9 (16/11--20/11/2026):** [Tích hợp Backend và
Frontend](1.9-week9/)

-   Rà soát cấu trúc dự án hiện có và tổ chức các thành phần xử lý AI
    cùng các dịch vụ Backend.
-   Tích hợp kết quả inference và đặc trưng trích xuất vào luồng xử lý
    trạng thái tài xế.
-   Phát triển hoặc điều chỉnh các dịch vụ Backend để tiếp nhận kết quả
    phân tích, quản lý trạng thái tài xế và sự kiện.
-   Kết nối Frontend với Backend API để hiển thị thông tin giám sát.
-   Chuẩn bị và kiểm thử luồng cảnh báo cục bộ, đồng thời xác định các
    vấn đề tích hợp và những trường hợp cần tiếp tục xác minh.

**Tuần 10 (23/11--27/11/2026):** [Kiểm thử cục bộ, tối ưu và bàn giao dự
án](1.10-week10/)

-   Thực hiện kiểm thử trên bản sao cục bộ của dự án, rà soát tình trạng
    triển khai và nghiệm thu các giai đoạn phát triển đã hoàn thành.
-   Kiểm tra quá trình tải mô hình pretrained và inference trên video;
    phân tích kết quả nhận diện, các trường hợp nhận diện nhầm hoặc bỏ
    sót.
-   Rà soát quy trình khởi chạy Backend và Frontend, các thư viện phụ
    thuộc và quy trình vận hành cục bộ.
-   Khắc phục hoặc ghi nhận các vấn đề về môi trường, tích hợp và hiệu
    năng phát hiện trong quá trình kiểm thử.
-   Tổng hợp báo cáo hoàn thành, báo cáo kiểm thử, hướng dẫn khởi chạy
    và tài liệu về pipeline nghiên cứu.
-   Chuẩn bị bộ mã nguồn bàn giao cho các thành viên và kiểm tra tính
    toàn vẹn của gói bàn giao.

### Tổng kết tiến độ

Năm tuần đầu tiên tập trung xây dựng kiến thức nền tảng về AWS và
Generative AI. Năm tuần tiếp theo vận dụng kiến thức Computer Vision và
AI vào dự án Driver Drowsiness & Distraction Detection.

Quá trình thực hiện dự án đi từ nghiên cứu bài toán, xác định yêu cầu,
thiết kế kiến trúc, phát triển pipeline Edge AI, tích hợp
Backend--Frontend đến kiểm thử cục bộ và hoàn thiện tài liệu.

Nội dung triển khai trong Worklog này tập trung vào **phiên bản local**
của dự án. Các dịch vụ AWS được nghiên cứu và trình bày trong phần kiến
trúc Cloud và proposal; trang tổng quan này không khẳng định kiến trúc
AWS đã được triển khai.

Worklog bao gồm **10 tuần, từ ngày 21/09 đến ngày 27/11/2026**.
