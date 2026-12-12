# aws-fully-private-vpc

Đồ án môn Điện toán đám mây (HK1 2026-2027): **Fully Private VPC: Accessing S3, DynamoDB, and SSM via VPC Endpoints Without Internet**

- Sinh viên: 23110177 (làm một mình)
- GVHD: Huỳnh Xuân Phụng
- Môi trường: AWS Academy Learner Lab, region us-east-1

## Kiến trúc
![Sơ đồ kiến trúc](docs/architecture.png)

VPC `fullyprivate-vpc` (10.0.0.0/16) gồm 2 private subnet ở 2 AZ, không có Internet Gateway và NAT Gateway. Truy cập S3 và DynamoDB qua Gateway Endpoint. Interface Endpoint (ssm, ssmmessages, ec2messages, logs) và EC2 quản lý qua Session Manager là phần dự kiến cho tuần 2.

## Tiến độ
- Tuần 1: đã dựng VPC, 2 Gateway Endpoint, S3 bucket, bảng DynamoDB và gắn tag bằng AWS Console.
- Tuần 2: Interface Endpoint, EC2 qua SSM, kiểm tra không có đường ra Internet, endpoint policy.
- IaC (CloudFormation) sẽ bổ sung ở các tuần sau.

## Cấu trúc repository
- `docs/`: sơ đồ kiến trúc
- `evidence/week-1/`: ảnh chụp bằng chứng tuần 1
- `worklog/`: nhật ký công việc theo tuần
