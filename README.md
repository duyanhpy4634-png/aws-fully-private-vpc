# aws-fully-private-vpc

Đồ án môn Điện toán đám mây (HK1 2026-2027): **Fully Private VPC: Accessing S3, DynamoDB, and SSM via VPC Endpoints Without Internet**

- Sinh viên: 23110177 (làm một mình)
- GVHD: Huỳnh Xuân Phụng
- Môi trường: AWS Academy Learner Lab, region us-east-1

## Kiến trúc
![Sơ đồ kiến trúc](docs/architecture.png)

VPC `fullyprivate-vpc` (10.0.0.0/16) gồm 2 private subnet ở 2 AZ, không có Internet Gateway và NAT Gateway. Truy cập S3 và DynamoDB qua Gateway Endpoint, có endpoint policy giới hạn theo bucket và bảng. Interface Endpoint (ssm, ssmmessages, ec2messages, logs) và EC2 quản lý qua Session Manager được bật khi làm bài và xóa sau mỗi buổi để tiết kiệm chi phí. VPC Flow Logs ghi vào S3 và alarm CloudWatch theo dõi lưu lượng `NetworkOut` của EC2.

## Tiến độ
- Tuần 1: dựng VPC, 2 Gateway Endpoint (S3, DynamoDB), S3 bucket, bảng DynamoDB và gắn tag bằng AWS Console.
- Tuần 2: triển khai 4 Interface Endpoint, EC2 trong private subnet qua Session Manager, kiểm tra S3/DynamoDB qua endpoint, chứng minh không có đường ra Internet, siết endpoint policy cho S3, so sánh chi phí với NAT Gateway.
- Tuần 3: đã hoàn thành. Viết CloudFormation cho toàn bộ hạ tầng (`iac/`), siết endpoint policy cho DynamoDB, bật VPC Flow Logs (ghi vào S3) và alarm CloudWatch.
- Tuần 4 (dự kiến): quay video demo bằng cách triển khai lại từ template, hoàn thiện báo cáo cuối, báo cáo chi phí và README.

## Triển khai bằng CloudFormation
Template: `iac/fully-private-vpc.yaml`. Tạo stack trong CloudFormation (region us-east-1) với các tham số chính:
- `CreateInterfaceEndpoints`, `CreateEc2`: mặc định `false`, đặt `true` khi cần kiểm tra (tính phí theo giờ).
- `CreateFlowLogs`: bật VPC Flow Logs ghi vào S3 của stack.
- `BucketName`, `TableName`: tên bucket (duy nhất toàn cầu) và bảng DynamoDB.

Sau khi dùng xong: làm rỗng (Empty) bucket rồi xóa stack để xóa toàn bộ tài nguyên tính phí.

## Cấu trúc repository
- `docs/`: sơ đồ kiến trúc, so sánh chi phí (`cost-comparison.md`)
- `iac/`: template CloudFormation
- `policies/`: endpoint policy của S3 và DynamoDB
- `evidence/week-1/`, `week-2/`, `week-3/`: ảnh chụp bằng chứng từng tuần
- `worklog/`: nhật ký công việc theo tuần
