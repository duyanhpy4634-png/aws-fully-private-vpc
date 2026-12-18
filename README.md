# aws-fully-private-vpc

Đồ án môn Điện toán đám mây (HK1 2026-2027): **Fully Private VPC: Accessing S3, DynamoDB, and SSM via VPC Endpoints Without Internet**

- Sinh viên: 23110177 (làm một mình)
- GVHD: Huỳnh Xuân Phụng
- Môi trường: AWS Academy Learner Lab, region us-east-1

## Kiến trúc
![Sơ đồ kiến trúc](docs/architecture.png)

VPC `fullyprivate-vpc` (10.0.0.0/16) gồm 2 private subnet ở 2 AZ, không có Internet Gateway và NAT Gateway. Truy cập S3 và DynamoDB qua Gateway Endpoint. Interface Endpoint (ssm, ssmmessages, ec2messages, logs) và EC2 quản lý qua Session Manager đã triển khai ở tuần 2; Interface Endpoint được xóa sau mỗi buổi làm để tiết kiệm chi phí.

## Tiến độ
- Tuần 1: đã dựng VPC `fullyprivate-vpc`, 2 Gateway Endpoint (S3, DynamoDB), S3 bucket, bảng DynamoDB và gắn tag bằng AWS Console.
- Tuần 2: đã hoàn thành. Triển khai 4 Interface Endpoint (ssm, ssmmessages, ec2messages, logs), EC2 trong private subnet quản lý qua Session Manager, kiểm tra S3/DynamoDB qua endpoint, chứng minh không có đường ra Internet, siết endpoint policy cho S3 và so sánh chi phí với NAT Gateway. Interface Endpoint được xóa sau mỗi buổi làm để tiết kiệm chi phí.
- Tuần 3 (dự kiến): CloudFormation dựng toàn bộ VPC (`iac/`), CloudWatch và VPC Flow Logs, siết endpoint policy cho DynamoDB như đã làm với S3, chuẩn bị báo cáo cuối kèm video.

## Cấu trúc repository
- `docs/`: sơ đồ kiến trúc
- `evidence/week-1/`: ảnh chụp bằng chứng tuần 1
- `worklog/`: nhật ký công việc theo tuần
