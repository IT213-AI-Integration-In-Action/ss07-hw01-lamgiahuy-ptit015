# BÀI 1: Phân tích & Lựa chọn - Giải quyết lỗi không tương thích số chiều vector (Dimension Mismatch)

Đáp án lựa chọn: Phương án C

Giải thích lý do lựa chọn:
Phương án C là giải pháp tối ưu nhất dưới góc nhìn Kiến trúc Hệ thống (System Architecture), Thiết kế Cơ sở Dữ liệu (Database Design), Quản lý Hạ tầng (Dev/Prod Parity), và Kiểm thử Ngữ nghĩa (Semantic Search Quality). Cụ thể như sau:

1. Đảm bảo Nguyên tắc Đồng nhất Môi trường (Dev/Prod Parity - 12-Factor App Methodology):
- Giữ nguyên cấu hình schema cơ sở dữ liệu `vector(1536)` thống nhất giữa môi trường Dev (Local) và Production.
- Tránh tình trạng "Database Drift" (sai lệch cấu trúc DB giữa các môi trường). Việc sử dụng các công cụ quản lý cơ sở dữ liệu như Flyway hay Liquibase sẽ trở nên vô cùng đơn giản, an toàn vì chỉ có một bản script DDL duy nhất được áp dụng cho mọi môi trường mà không cần dùng các câu lệnh điều kiện phức tạp theo Spring Profile.

2. Bảo vệ An toàn Hạ tầng & Hiệu năng Database (PostgreSQL / pgvector):
- Trong `pgvector`, số chiều vector (dimension) liên kết chặt chẽ với cấu trúc chỉ mục (Index) như HNSW (Hierarchical Navigable Small World) hoặc IVFFlat. Việc cố định 1536 chiều giúp cấu hình chỉ mục (distance function như `vector_cosine_ops`) trên Local và Prod hoàn toàn nhất quán.
- Không phát sinh rủi ro mất mát dữ liệu hoặc phải Re-index lại toàn bộ bảng dữ liệu lớn trên Production.

3. Bảo đảm Chất lượng Đánh giá Ngữ nghĩa & Phân hệ RAG (Retrieval-Augmented Generation):
- Không không gian embedding nào của 384 chiều (từ `all-minilm`) có thể khớp ngữ nghĩa trực tiếp với không gian 1536 chiều (từ `text-embedding-3-small`). Nếu sử dụng model khác số chiều ở Local, các thử nghiệm về Cosine Similarity, ngưỡng tìm kiếm (threshold), và thuật toán Top-3 Ticket gợi ý trên Local sẽ hoàn toàn vô nghĩa và không phản ánh đúng hành vi trên Production.
- Bằng cách chọn một model chạy Local có đầu ra 1536 chiều (như `nomic-embed-text` được cấu hình output 1536 chiều hoặc các model 1536 chiều tương đương trên Ollama) hoặc cấp API Key dùng thử/Nội bộ của OpenAI cho đội Dev, kết quả tìm kiếm Cosine Similarity thu được trên Local sẽ có độ tương thích cao hoặc tương đương với Prod, đảm bảo logic mã nguồn Java và kết quả kiểm thử RAG chính xác.

4. Tối ưu Chi phí & Bảo mật (Security & Cost Balance):
- Việc dùng mô hình local 1536 chiều giải quyết triệt để bài toán chi phí API Cloud cho Dev.
- Trường hợp dùng API Key OpenAI giới hạn (quota-capped key/Dev proxy), hệ thống vẫn đảm bảo tính bảo mật khi không hardcode API Key và kiểm soát được ngân sách phát triển.

Phân tích các phương án loại trừ:

1. Nhược điểm và Rủi ro của Phương án A:
- Rủi ro vận hành (Operational Risk) cực kỳ cao: Việc trực tiếp chạy lệnh DDL SQL sửa đổi kiểu dữ liệu cột từ `vector(384)` sang `vector(1536)` khi deploy lên Production rất dễ gây ra sự cố downtime, lỗi khóa bảng (Table Lock), hoặc lỗi thực thi migration script nếu bảng đã chứa dữ liệu.
- Phá vỡ quản lý phiên bản Database (Schema Migration): Các công cụ tự động hóa CI/CD như Flyway/Liquibase không thiết kế để thường xuyên chuyển đổi qua lại kiểu dữ liệu của cùng một cột theo môi trường. Điều này dẫn đến nguy cơ sai lệch schema nghiêm trọng khi nâng cấp hệ thống.
- Phải Re-index toàn bộ dữ liệu: Khi đổi số chiều của cột, tất cả các chỉ mục `HNSW` hoặc `IVFFlat` phục vụ tìm kiếm vector sẽ bị vô hiệu hóa hoặc xóa bỏ, buộc hệ thống phải tính toán tạo lại index (rất tốn dung lượng CPU/RAM và thời gian trên DB Production).

2. Nhược điểm và Rủi ro của Phương án B:
- Vi phạm nguyên tắc thiết kế Cơ sở Dữ liệu & Clean Code: Tạo hai bảng riêng biệt (`vector_store_local` và `vector_store_prod`) trong cùng cơ sở dữ liệu làm phình to schema, gây rác DB và làm phức tạp hóa mã nguồn ứng dụng (phải quản lý tên bảng động qua `@Value` hoặc các class Configuration riêng).
- Lừa dối kết quả kiểm thử (Misleading Integration Test): Dù giải quyết được lỗi văng ngoại lệ SQL Exception ở Local, nhưng dữ liệu vector 384 chiều lưu ở `vector_store_local` có phân bố khoảng cách (distance distribution) hoàn toàn khác với vector 1536 chiều trên Prod. Nhân viên lập trình (Developer) sẽ thấy hệ thống chạy trên Local ra kết quả Top-3 ticket không giống với thực tế khi chạy Prod, làm giảm lòng tin vào phân hệ RAG.
- Tiềm ẩn rủi ro nhầm lẫn môi trường (Cross-environment Data Leak): Việc định nghĩa các tên bảng động theo Profile rất dễ dẫn đến lỗi cấu hình trong file `application-prod.yml`, vô tình ghi nhầm dữ liệu Prod vào bảng Local hoặc ngược lại nếu cấu hình profile bị ghi đè khi deploy container (Docker/K8s).
