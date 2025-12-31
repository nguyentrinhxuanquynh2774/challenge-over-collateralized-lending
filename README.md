# ĐỒ ÁN CHALLENGE 5: OVER-COLLATERALIZED LENDING

## Introduction

Dự án này là lời giải cho **Challenge 5: Over-Collateralized Lending** thuộc hệ sinh thái **SpeedRunEthereum**.  
Bài tập tập trung vào việc xây dựng một **nền tảng vay – cho vay phi tập trung**, trong đó người dùng phải **thế chấp tài sản có giá trị cao hơn khoản vay** nhằm đảm bảo an toàn cho hệ thống.

Smart contract chịu trách nhiệm:
- Quản lý tài sản thế chấp
- Tính toán hạn mức vay dựa trên giá trị collateral
- Kiểm soát rủi ro khi giá tài sản biến động
- Thực hiện cơ chế thanh lý (liquidation)

---

### Các tính năng đã hoàn thành
- **Deposit Collateral:** Cho phép người dùng gửi tài sản thế chấp vào Smart Contract.
- **Borrow:** Cho phép vay token dựa trên giá trị tài sản thế chấp và tỷ lệ thế chấp yêu cầu.
- **Repay:** Người dùng có thể hoàn trả khoản vay để lấy lại collateral.
- **Health Factor:** Theo dõi mức độ an toàn của khoản vay khi giá tài sản thay đổi.
- **Liquidation:** Cho phép thanh lý vị thế vay nếu collateral không còn đủ giá trị đảm bảo.
---

## Yêu cầu môi trường 

Để chạy dự án, máy tính cần cài đặt:
- **NodeJS** (v16.x hoặc mới hơn)
- **Yarn** (khuyến nghị)
- **Git**
- **Trình duyệt Chrome**
- **Ví MetaMask**

---

## Hướng dẫn chạy 

Mở **3 cửa sổ Terminal riêng biệt** và chạy các lệnh sau theo đúng thứ tự.

### Bước 1: Cài đặt thư viện và chạy Blockchain cục bộ (Hardhat Node)
```bash
yarn install
yarn chain
```
### Bước 3: Triển khai Smart Contract lên Localhost
```bash
yarn deploy
```
### Bước 4: Khởi chạy giao diện người dùng (Frontend)
```bash
yarn start
```
### Bước 5: Truy cập: http://localhost:3000 để tương tác.

## ⚙️ Cấu hình mạng & Triển khai (Deployment)

---

### Môi trường (Local)

- Dự án được cấu hình mặc định chạy trên **Hardhat local blockchain**.
- Cấu hình này nằm trong file `scaffold.config.ts`:

```ts
targetNetworks: [chains.hardhat]




