Việc thiếu `CascadeType.ALL` (hoặc các cascade phù hợp như `PERSIST`, `MERGE`) có thể gây lỗi vì khi thao tác với entity cha (ví dụ `Prescription`), Hibernate không tự động lan truyền (cascade) các thao tác đó xuống các entity con (ví dụ danh sách `medicines`). Khi lưu entity cha, nếu các entity con chưa được persist trước đó, Hibernate sẽ báo lỗi kiểu “transient object” do các đối tượng con chưa có trạng thái quản lý trong persistence context. Nói cách khác, không có cascade thì lập trình viên phải tự lưu từng entity con trước, nếu không sẽ phát sinh lỗi.

Nên sử dụng `FetchType.LAZY` cho danh sách chi tiết thuốc vì:
- Tránh tải dữ liệu không cần thiết: danh sách thuốc thường có thể lớn, nếu dùng `EAGER` thì mỗi lần truy vấn `Prescription` đều load toàn bộ danh sách thuốc, gây tốn tài nguyên.
- Cải thiện hiệu năng: chỉ khi nào thực sự truy cập đến danh sách thuốc thì Hibernate mới thực hiện truy vấn để lấy dữ liệu.
- Giảm overhead bộ nhớ và số lượng query không cần thiết trong các trường hợp chỉ cần thông tin cơ bản của entity cha.

Do đó, `LAZY` giúp tối ưu hiệu suất và phù hợp với các quan hệ one-to-many hoặc many-to-many có dữ liệu lớn.