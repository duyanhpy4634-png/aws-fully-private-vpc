# So sánh chi phí: VPC Endpoint và NAT Gateway (us-east-1)

Giá tham chiếu ngày 14/12/2026, tháng tính 730 giờ. Nguồn:
- https://aws.amazon.com/vpc/pricing/
- https://aws.amazon.com/privatelink/pricing/
- https://docs.aws.amazon.com/vpc/latest/privatelink/vpce-gateway.html

Đã đối chiếu đơn giá với các trang giá và tài liệu chính thức của AWS ngày 14/12/2026 (ảnh: evidence/week-2/w2_13_pricing_check.png).

## Đơn giá
| Thành phần | Phí theo giờ | Phí theo GB |
|---|---|---|
| Gateway endpoint (S3, DynamoDB) | 0 | 0 |
| Interface endpoint | 0,01 USD / AZ | 0,01 USD (1 PB đầu) |
| NAT Gateway | 0,045 USD | 0,045 USD |

## Phương án so sánh (ước tính với 10 GB/tháng)
| Phương án | Phí cố định/tháng | Tổng ước tính |
|---|---|---|
| Gateway (S3, DynamoDB) + 4 Interface endpoint × 2 AZ (thiết kế của đồ án) | 8 × 0,01 × 730 = 58,40 USD | ≈ 58,5 USD |
| NAT Gateway 1 AZ, không endpoint | 0,045 × 730 = 32,85 USD | ≈ 33,3 USD |
| NAT Gateway 2 AZ | 65,70 USD | ≈ 66,2 USD |

## Nhận xét
- Gateway endpoint miễn phí nên luôn nên dùng cho S3 và DynamoDB.
- Ở lưu lượng thấp NAT Gateway rẻ hơn, nhưng mở đường ra Internet nên không đạt yêu cầu không Internet; thiết kế dùng endpoint trả thêm phí để cô lập mạng.
- Điểm hòa vốn theo lưu lượng S3 khoảng 570 GB/tháng: (58,40 - 32,85) / 0,045 USD.
- Learner Lab có ngân sách 50 USD: để 8 đơn vị Interface endpoint chạy 4 tuần (672 giờ × 0,08 USD/giờ) khoảng 53,76 USD, nên xóa sau mỗi buổi làm.
- Chi phí thực tế buổi ngày 14/12: Interface endpoint chạy khoảng 1-2 giờ (tính tròn giờ), ước tính 0,08-0,16 USD.

Chưa tính phí địa chỉ IPv4 công cộng của NAT Gateway và phí truyền dữ liệu ra Internet.
