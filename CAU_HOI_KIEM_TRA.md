# TỔNG HỢP CÂU HỎI KIỂM TRA - LẬP TRÌNH C#

## PHẦN 1: CƠ BẢN (LAB 1)

### Câu 1: Nhập xuất cơ bản
**Đề bài:** Viết chương trình nhập vào tên và tuổi, sau đó in ra màn hình thông báo "Xin chào [tên], bạn [tuổi] tuổi!".

**Kiến thức cần:** Console.ReadLine(), Console.WriteLine(), string interpolation ($"...")

---

### Câu 2: Tính toán diện tích
**Đề bài:** Viết chương trình tính diện tích của hình chữ nhật khi người dùng nhập chiều dài và chiều rộng.

**Kiến thức cần:** Nhập xuất, phép toán số học, int.Parse()

---

### Câu 3: Chuyển đổi nhiệt độ
**Đề bài:** Viết chương trình chuyển đổi nhiệt độ từ độ C sang độ F. Công thức: F = (C × 9/5) + 32

**Kiến thức cần:** double, phép toán, công thức chuyển đổi

---

### Câu 4: Kiểm tra số chẵn lẻ
**Đề bài:** Viết chương trình nhập vào một số nguyên và kiểm tra xem số đó có phải là số chẵn hay không.

**Kiến thức cần:** if-else, toán tử %, điều kiện logic

---

### Câu 5: Tính tổng và tích
**Đề bài:** Viết chương trình tính tổng và tích của hai số nhập từ bàn phím.

**Kiến thức cần:** Phép toán cơ bản (+, *)

---

### Câu 6: Kiểm tra số dương, âm, không
**Đề bài:** Viết chương trình kiểm tra xem một số nhập vào có phải là số dương, số âm hay số không.

**Kiến thức cần:** if-else if-else, so sánh (>, <, ==)

---

### Câu 7: Kiểm tra năm nhuận
**Đề bài:** Viết chương trình kiểm tra xem một năm nhập vào có phải là năm nhuận hay không.

**Điều kiện:** Năm nhuận nếu:
- Chia hết cho 4 VÀ không chia hết cho 100
- HOẶC chia hết cho 400

**Kiến thức cần:** Toán tử logic (&&, ||), toán tử %

---

### Câu 8: Bảng cửu chương
**Đề bài:** Viết chương trình in ra bảng cửu chương từ 1 đến 10.

**Kiến thức cần:** Vòng lặp for lồng nhau

---

### Câu 9: Tính giai thừa
**Đề bài:** Viết chương trình tính giai thừa của một số nguyên dương n.

**Công thức:** n! = 1 × 2 × 3 × ... × n

**Kiến thức cần:** Vòng lặp for, biến tích lũy, long (số lớn)

---

### Câu 10: Kiểm tra số nguyên tố
**Đề bài:** Viết chương trình kiểm tra xem một số có phải là số nguyên tố hay không.

**Điều kiện:** Số nguyên tố là số > 1 và chỉ chia hết cho 1 và chính nó.

**Kiến thức cần:** Vòng lặp, Math.Sqrt(), break, biến bool

---

## PHẦN 2: MẢNG VÀ HÀM (LAB 2)

### Câu 11: Tính tổng số chẵn trong mảng
**Đề bài:** Viết hàm tính tổng của tất cả các số chẵn trong một mảng n phần tử nhập từ bàn phím.

**Kiến thức cần:** Mảng (int[]), foreach, hàm trả về giá trị

---

### Câu 12: Tìm số nguyên tố trong mảng
**Đề bài:** Viết chương trình kiểm tra và in ra các số nguyên tố trong mảng n phần tử.

**Kiến thức cần:** Mảng, hàm bool IsPrime(), vòng lặp

---

### Câu 13: Đếm số dương và số âm
**Đề bài:** Viết một hàm để đếm số lượng số âm và số dương trong một mảng gồm n phần tử nhập từ bàn phím.

**Kiến thức cần:** Mảng, hàm void, biến đếm

---

### Câu 14: Tìm số lớn thứ hai
**Đề bài:** Viết hàm để tìm số lớn thứ hai trong một mảng các số nguyên.

**Kiến thức cần:** Thuật toán tìm kiếm, int.MinValue, logic so sánh

---

### Câu 15: Hoán vị hai số
**Đề bài:** Viết hàm hoán vị 2 số nguyên a và b nhập từ bàn phím.

**Kiến thức cần:** Tham chiếu (ref), biến tạm (temp)

---

### Câu 16: Sắp xếp mảng
**Đề bài:** Viết hàm sắp xếp mảng số thực n phần tử nhập từ bàn phím theo chiều tăng dần.

**Kiến thức cần:** Array.Sort(), mảng double[]

---

## PHẦN 3: LẬP TRÌNH HƯỚNG ĐỐI TƯỢNG (LAB 3)

### Câu 17: Quản lý cán bộ
**Đề bài:** Xây dựng hệ thống quản lý cán bộ với các yêu cầu:

**Lớp CanBo (lớp cha):**
- Thuộc tính: HoTen, NamSinh, GioiTinh, DiaChi
- Phương thức: Nhap(), HienThi()

**Các lớp con:**
- **CongNhan:** thêm thuộc tính Bac (vd: 3/7)
- **KySu:** thêm thuộc tính NganhDaoTao
- **NhanVien:** thêm thuộc tính CongViec

**Lớp QLCB (Quản lý cán bộ):**
- Phương thức: NhapCanBo(), TimKiemTheoTen(), HienThiDanhSach()

**Kiến thức cần:** Class, kế thừa (inheritance), override, List<T>, polymorphism

---

### Câu 18: Quản lý tài liệu
**Đề bài:** Xây dựng hệ thống quản lý tài liệu với các yêu cầu:

**Lớp TaiLieu (lớp cha):**
- Thuộc tính: MaTaiLieu, TenNhaXuatBan, SoBanPhatHanh
- Phương thức: Nhap(), HienThi(), LoaiTaiLieu()

**Các lớp con:**
- **Sach:** thêm TenTacGia, SoTrang
- **TapChi:** thêm SoPhatHanh, ThangPhatHanh
- **Bao:** thêm NgayPhatHanh

**Lớp QuanLyTaiLieu:**
- Phương thức: NhapTaiLieu(), HienThiTatCa(), TimKiemTheoLoai()

**Kiến thức cần:** Kế thừa, override, List<T>, switch-case

---

### Câu 19: Quản lý tuyển sinh
**Đề bài:** Xây dựng hệ thống quản lý tuyển sinh với các yêu cầu:

**Lớp ThiSinh (lớp cha):**
- Thuộc tính: SoBaoDanh, HoTen, DiaChi, UuTien, Diem1, Diem2, Diem3
- Phương thức: Nhap(), HienThi(), TongDiem(), Khoi(), IsTrungTuyen()

**Các lớp con:**
- **ThiSinhKhoiA:** Toán - Lý - Hóa (điểm chuẩn: 15)
- **ThiSinhKhoiB:** Toán - Hóa - Sinh (điểm chuẩn: 16)
- **ThiSinhKhoiC:** Văn - Sử - Địa (điểm chuẩn: 13.5)

**Lớp TuyenSinh:**
- Phương thức: NhapThiSinh(), HienThiTrungTuyen(), TimKiemTheoSBD()

**Kiến thức cần:** Kế thừa, override, logic điều kiện, List<T>

---

### Câu 20: Quản lý khu phố
**Đề bài:** Xây dựng hệ thống quản lý khu phố với các yêu cầu:

**Lớp Nguoi:**
- Thuộc tính: CMND, HoTen, Tuoi, NamSinh, NgheNghiep
- Phương thức: Nhap(), HienThi()

**Lớp HoDan:**
- Thuộc tính: SoNha, SoThanhVien, List<Nguoi> ThanhVien
- Phương thức: Nhap(), HienThi(), CoNguoiTen()

**Lớp KhuPho:**
- Phương thức: NhapDanhSachHoDan(), HienThiTatCa(), TimKiemTheoTen(), TimKiemTheoSoNha()

**Kiến thức cần:** Class composition, List<T>, nested objects

---

### Câu 21: Quản lý khách sạn
**Đề bài:** Xây dựng hệ thống quản lý khách sạn với các yêu cầu:

**Lớp Nguoi:**
- Thuộc tính: HoTen, NamSinh, CMND
- Phương thức: Nhap(), HienThi()

**Lớp KhachThue:**
- Thuộc tính: Nguoi ThongTinCaNhan, SoNgayTro, LoaiPhong, GiaPhong
- Phương thức: Nhap(), HienThi(), TinhTien()

**Lớp KhachSan:**
- Phương thức: NhapDanhSachKhach(), HienThiTatCa(), TimKiemTheoTen(), TinhTienTheoCMND()

**Kiến thức cần:** Class composition, tính toán tiền, List<T>

---

## PHẦN 4: CÂU HỎI LÝ THUYẾT

### Câu 22: Kế thừa (Inheritance)
**Hỏi:** 
- Kế thừa là gì? Lợi ích của kế thừa?
- Từ khóa nào để kế thừa trong C#?
- Lớp con có thể kế thừa những gì từ lớp cha?

---

### Câu 23: Override và Virtual
**Hỏi:**
- Từ khóa `virtual` và `override` dùng để làm gì?
- Sự khác biệt giữa override và overload?

---

### Câu 24: List<T>
**Hỏi:**
- List<T> là gì? Khác gì với mảng thông thường?
- Các phương thức thường dùng của List<T>?

---

### Câu 25: Tham chiếu (ref)
**Hỏi:**
- Từ khóa `ref` dùng để làm gì?
- Sự khác biệt giữa truyền tham trị và tham chiếu?

---

### Câu 26: Null-coalescing operator
**Hỏi:**
- Toán tử `??` trong `Console.ReadLine() ?? ""` có ý nghĩa gì?

---

### Câu 27: String interpolation
**Hỏi:**
- Sự khác biệt giữa `$"{name}"` và `String.Format("{0}", name)`?

---

### Câu 28: Access Modifiers
**Hỏi:**
- Phân biệt public, private, protected?
- Khi nào nên dùng mỗi loại?

---

### Câu 29: Constructor
**Hỏi:**
- Constructor là gì? Vai trò của constructor?
- Có thể có nhiều constructor trong một class không?

---

### Câu 30: Polymorphism
**Hỏi:**
- Đa hình (Polymorphism) là gì?
- Cho ví dụ về đa hình trong các bài lab?

---

## PHẦN 5: BÀI TẬP NÂNG CAO

### Câu 31: Tìm số Fibonacci thứ n
**Đề bài:** Viết chương trình tìm số Fibonacci thứ n (dãy: 0, 1, 1, 2, 3, 5, 8, 13, ...)

---

### Câu 32: Đảo ngược mảng
**Đề bài:** Viết hàm đảo ngược một mảng số nguyên mà không dùng Array.Reverse()

---

### Câu 33: Tìm phần tử xuất hiện nhiều nhất
**Đề bài:** Viết hàm tìm phần tử xuất hiện nhiều nhất trong mảng

---

### Câu 34: Kiểm tra mảng đối xứng
**Đề bài:** Viết hàm kiểm tra xem một mảng có phải là mảng đối xứng (palindrome) không

---

### Câu 35: Sắp xếp Bubble Sort
**Đề bài:** Viết hàm sắp xếp mảng theo thuật toán Bubble Sort (không dùng Array.Sort())

---

## HƯỚNG DẪN ÔN TẬP

### Mức độ ưu tiên:
1. **Cơ bản (Câu 1-10):** Nắm vững trước khi học tiếp
2. **Mảng và Hàm (Câu 11-16):** Quan trọng cho lập trình thực tế
3. **OOP (Câu 17-21):** Trọng tâm của lập trình C#
4. **Lý thuyết (Câu 22-30):** Cần hiểu rõ khái niệm
5. **Nâng cao (Câu 31-35):** Luyện tập thêm

### Cách luyện tập hiệu quả:
1. Đọc đề bài và phân tích yêu cầu
2. Viết giải thuật (pseudocode) trước khi code
3. Tự code không nhìn đáp án
4. Chạy thử và debug
5. So sánh với code mẫu trong các lab
6. Làm lại nhiều lần cho đến khi thuộc

### Checklist kiến thức cần nắm:
- [ ] Nhập xuất cơ bản (Console.ReadLine/WriteLine)
- [ ] Các kiểu dữ liệu (int, double, string, bool)
- [ ] Cấu trúc điều khiển (if-else, switch-case)
- [ ] Vòng lặp (for, foreach, while)
- [ ] Mảng (khai báo, truy xuất, duyệt)
- [ ] Hàm (tham số, return, ref)
- [ ] Class và Object
- [ ] Kế thừa (inheritance)
- [ ] Override và Polymorphism
- [ ] List<T> và Collections
- [ ] String manipulation

---

**Chúc bạn ôn tập tốt và đạt kết quả cao trong kỳ thi! 🎯**
