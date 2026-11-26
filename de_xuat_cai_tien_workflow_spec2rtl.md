# Đề Xuất Cải Tiến Tầng `WORKFLOW` Cho Spec2RTL-Agent (Phân Tích Lỗ Hổng & Phương Án Vá)

**Tài liệu nền:** *Spec2RTL-Agent* ([arXiv:2506.13905v2](https://arxiv.org/abs/2506.13905), Fig. 3 & Sec. IV–VI).
**Phạm vi tài liệu:** Tập trung **100% vào thiết kế luồng chạy, đồ thị trạng thái, điều kiện rẽ nhánh, cơ chế backtracking và vòng lặp điều phối (Workflow)** — phần việc chính của bạn — đồng thời chỉ rõ điểm cắm (*interface*) sang phần việc của 3 thành viên làm **Hook**, **RAG**, và **Skill**.

---

## 1. Nhìn Lại Luồng Cũ (`Fig. 3`): Workflow Hiện Tại Đang "Lủng" Ở Đâu?

Nếu tách riêng phần **Workflow** (bộ khung điều phối luồng chạy) ra khỏi prompt hay công cụ phụ trợ, thiết kế trong `Fig. 3` của Spec2RTL-Agent đang bộc lộ **6 lỗ hổng cấu trúc** trực tiếp gây ra `# Intervention = 4.33` và `# Coding = 9.11` (`Table I`):

| Mã lỗ hổng | Vị trí trên `Fig. 3` | Biểu hiện lủng trong bài báo | Hệ quả vận hành |
| :--- | :--- | :--- | :--- |
| **WF-1** | Giữa **Module 1 $\rightarrow$ Module 2** | Đẩy thẳng `Implementation Plan` sang Coding, không có cổng kiểm tra độ rõ ràng của Spec trước khi code. | Lỗi hiểu lệch Spec/interface (`Scenario 1`, Fig. 6) đi xuyên qua nhiều vòng Coding rồi mới nổ ở Module 3 và gọi người. |
| **WF-2** | Cửa vào **Module 2** (`Sub-Func 1 .. N`) | Thực thi các hàm con theo **chuỗi tuần tự tuyến tính** (`Implement Each Sub-Func Sequentially`), không dùng đồ thị phụ thuộc (DAG). | Không chạy song song được các nhánh độc lập; khi hàm sau fail, `Analysis Agent` phải đọc lại toàn bộ lịch sử để đoán lỗi. |
| **WF-3** | Bên trong **Module 2** (`Pseudo -> Python -> C++`) | Mỗi tầng chạy **1 nhánh đơn sửa đè**, và giữa Python $\rightarrow$ C++ không có **Differential Gate** ép hai tầng chạy khớp hành vi trên cùng tập test. | Sửa đè dễ kẹt *local optimum* (`# Coding = 9.11`); code C++ có thể pass test riêng nhưng âm thầm lệch ngữ nghĩa với Python. |
| **WF-4** | Vòng **Adaptive Reflection** (`Choice 1–4`) | (a) `Choice 2` không có luồng cô lập trước khi quay lui (`Scenario 2`); (b) Thiếu checkpoint/re-verify hạ nguồn khi sửa hàm cũ; (c) Không có cơ chế ngắt vòng lặp bế tắc (*stagnation*). | Kẹt ở `MixColumns` không biết quay về `ShiftRows` (`Choice 4`), hoặc đốt token lặp đi lặp lại `Choice 3` không hiệu quả. |
| **WF-5** | Đuôi **Code Optimizer $\rightarrow$ HLS Tool $\rightarrow$ Output** | Đường đi **một chiều (Open-Loop)**: sau `HLS Tool` là kết thúc luôn, không có mũi tên quay ngược về `Reflection` hoặc `Code Optimizer`. | Không kiểm chứng được RTL sinh ra có khớp C++ hay không; lỗi HLS hoặc không đạt PPA (Sec. V-E) không thể tự sửa. |
| **WF-6** | Toàn bộ **Vòng lặp Coding & Reflection** | Mọi lỗi (kể cả lỗi syntax/signature) đều đẩy qua vòng LLM đồng nhất (`GPT-4o`), không phân tách *vòng lặp nhanh không tốn LLM* và *vòng lặp LLM*. | Lãng phí token và thời gian cho các lỗi có thể chặn ngay bằng static check/compiler trước khi gọi Agent phân tích. |

---

## 2. 6 Đề Xuất Cải Tiến Hợp Lý Cho Tầng `WORKFLOW`

Dưới đây là 6 phương án vá tương ứng với 6 lỗ hổng trên, hoàn toàn nằm trong quyền kiểm soát kiến trúc của người làm **Workflow**:

### Đề xuất 1: Thêm Cổng Chốt Đặc Tả Trước Khi Code (`Pre-Coding Ambiguity Gate`) — *Vá WF-1*
- **Cơ chế Workflow mới:** Ngay sau khi Module 1 tạo xong kế hoạch và đặc tả giao diện, Workflow không đẩy thẳng sang `Pseudo Coder` mà đi qua một nút kiểm tra rẽ nhánh:
  - Nhánh **Clear & Valid:** Đặc tả đủ thông số $\rightarrow$ cho qua Module 2.
  - Nhánh **Ambiguous / Incomplete:** Phát hiện thiếu kích thước mảng, mập mờ bên cắt key (như `Scenario 1`), hoặc thiếu điều kiện biên $\rightarrow$ gom toàn bộ câu hỏi thành **1 lượt hỏi người dùng duy nhất** ngay đầu quy trình (hoặc quay lại Module 1 bổ sung từ RAG) trước khi đốt token sinh code.
- **Lý do hợp lý:** Ngăn chặn lỗi ở tầng hiểu Spec lan xuống làm hỏng toàn bộ dây chuyền Coding phía sau (nhớ rằng `Table I` cho thấy lỗi hiểu Spec làm `# Intervention` tăng hơn 4 lần).

### Đề xuất 2: Chuyển Kế Hoạch Từ Tuần Tự Sang Đồ Thị Phụ Thuộc (`Dependency DAG Scheduler`) — *Vá WF-2*
- **Cơ chế Workflow mới:** Thay danh sách `Sub-Func 1 -> 2 -> ... -> N` bằng **DAG (Directed Acyclic Graph)** dựa trên luồng dữ liệu đầu vào/ra:
  - **Fan-out / Fan-in:** Các hàm con độc lập nhau (ví dụ `KeyExpansion` và `SubBytes`) được điều phối chạy song song.
  - **Traceability Scope:** Khi node $k$ fail, Workflow chỉ trích đúng tập các node tổ tiên trực tiếp trên đường đi dữ liệu dẫn tới node $k$ làm vùng nghi phạm, thay vì bắt `Reflection Agent` quét toàn bộ lịch sử.
- **Lý do hợp lý:** Rút ngắn thời gian thực thi tổng thể và thu hẹp không gian tìm lỗi cho tầng Reflection.

### Đề xuất 3: Nâng Cấp Luồng Sinh Mã Thành "Best-of-N Nhẹ + Differential Gate" — *Vá WF-3*
- **Cơ chế Workflow mới:**
  1. Ở tầng chi phí thấp (`Python` hoặc `Pseudocode`), thay vì sinh 1 bản rồi sửa đè 9–10 lần, cho phép Workflow phân nhánh **tạo song song $N$ ứng viên** ($N = 3..4$), chạy lọc qua bộ test và chọn duy nhất 1 ứng viên tốt nhất đi xuống `C++`.
  2. Đặt **Cross-Level Differential Gate** giữa `Python Coder` và `C++ Coder`: chỉ cho phép `C++` nhận dấu `Pass Verifier` khi chạy khớp đầu ra với `Python` trên cùng một tập test vector mở rộng (thay vì để Python và C++ chạy hai bộ test khác nhau).
- **Lý do hợp lý:** Tránh bẫy sửa đè *local optimum* và khóa chặt tính nhất quán ngữ nghĩa giữa các tầng trừu tượng.

### Đề xuất 4: Tái Thiết Kế `Adaptive Reflection` Thành "Cô Lập $\rightarrow$ Định Vị $\rightarrow$ Rollback Có Kiểm Soát" — *Vá WF-4*
Đây là **nâng cấp quan trọng nhất của tầng Workflow** để xử lý trực diện **Scenario 2 (Fig. 6)**:
- **Cơ chế Workflow mới gồm 3 mảnh ghép:**
  1. **Luồng rẽ nhánh `Isolation-First`:** Khi `Sub-Func k` fail tích hợp, Workflow **không** đẩy ngay sang `Analysis Agent` đoán mò. Node điều phối tự động chuyển sang chạy test đơn vị cô lập (*isolated test*) cho `Sub-Func k`:
     - Nếu *fail cô lập* $\rightarrow$ định tuyến thẳng **`Choice 3`** (lỗi chắc chắn ở `Sub-Func k`).
     - Nếu *pass cô lập* $\rightarrow$ chuyển vào luồng **`Upstream Localization`** (chạy đối chiếu snapshot trung gian theo thứ tự ngược hoặc tìm kiếm nhị phân trên các node tổ tiên của DAG để chỉ đích danh node `m < k` sai đầu tiên $\rightarrow$ tự động phát **`Choice 2`**).
  2. **Cơ chế `Checkpoint & Cascade Re-verify` cho `Choice 2`:** Lưu trạng thái sạch (*checkpoint*) sau mỗi node pass. Khi `Choice 2` quay lui sửa `Sub-Func m`, Workflow tự động đánh dấu *cần kiểm tra lại* (`stale`) toàn bộ chuỗi node hạ nguồn từ `m+1` đến `k` để đảm bảo sửa hàm trước không làm gãy hàm sau.
  3. **Bộ đếm chống kẹt (`Stagnation & Ping-Pong Breaker`):** Theo dõi số test pass qua từng vòng sửa và lịch sử nhảy `Choice 2 <-> Choice 3`. Nếu qua `K` vòng liên tiếp số lỗi không giảm hoặc nhảy lặp giữa 2 hàm $\rightarrow$ tự động ngắt vòng lặp, chuyển sang nhánh sinh lại từ đầu hoặc kích hoạt `Choice 4` sớm để tiết kiệm token.

### Đề xuất 5: Đóng Vòng Đuôi Pipeline Thành `Closed-Loop EDA & PPA Feedback` — *Vá WF-5*
- **Cơ chế Workflow mới:** Thay đường thẳng `Code Optimizer -> HLS Tool -> Output` bằng vòng lặp khép kín có 2 cổng hậu kiểm:
  - **Cổng 1 (`Synthesizability & RTL Equivalence Gate`):** Sau khi công cụ HLS (Stratus hoặc Bambu/Yosys nếu nhóm đổi sang open-source) xuất RTL, Workflow chạy kiểm tra biên dịch/co-sim đối chiếu với C++. Nếu fail $\rightarrow$ rẽ nhánh quay ngược về `Code Optimizer` (lỗi pragma/format) hoặc `Reflection` (lỗi ngữ nghĩa).
  - **Cổng 2 (`PPA Target Gate`):** Đọc chỉ số Latency/Throughput/Area từ báo cáo tổng hợp; nếu chưa đạt ngưỡng yêu cầu (và còn ngân sách vòng lặp), điều phối quay lại `Code Optimizer` thử cấu hình pragma/pipeline khác.
- **Lý do hợp lý:** Giải quyết lỗ hổng tác giả tự nêu ở Sec. V-E/VI (chưa tối ưu được PPA) và đảm bảo RTL cuối thực sự đúng chứ không chỉ "C++ đúng".

### Đề xuất 6: Tách Vòng Lặp Nhanh Không LLM & Điều Phối Model Phân Tầng — *Vá WF-6*
- **Cơ chế Workflow mới:**
  - **Two-Tier Retry Loop:** Tách vòng lặp sửa lỗi thành 2 tầng trong đồ thị:
    - *Vòng trong (Fast Deterministic Loop):* Sinh code $\rightarrow$ chạy ngay kiểm tra tĩnh/compiler $\rightarrow$ nếu lỗi syntax/shape thì trả lỗi thô về `Code Generator` sửa thẳng (bỏ qua `Verifier Agent`, `Prompt Optimizer`, `Analysis Agent`).
    - *Vòng ngoài (Semantic Reflection Loop):* Chỉ kích hoạt khi code đã sạch cú pháp/interface nhưng sai logic test hành vi.
  - **Model Escalation Policy:** Cấu hình Workflow dùng model nhanh/chi phí thấp cho các lượt sinh nháp và sửa lỗi vòng trong; chỉ tự động nâng lên model suy luận mạnh khi vào `Module 1`, `Reflection Agent`, hoặc khi một node bị fail quá 2 lần.

---

## 3. Sơ Đồ Kiến Trúc `Workflow` Sau Cải Tiến

```mermaid
flowchart TD
    SPEC["Spec Doc"] --> M1["Module 1: Understand & DAG Decompose"]
    M1 --> G1{"Pre-Coding Ambiguity Gate (WF-1)"}
    G1 -->|"Missing / Ambiguous"| H1["1-Shot Clarification / Re-Query RAG"]
    H1 --> M1
    G1 -->|"Clear Contract"| DAG["Dependency DAG Scheduler (WF-2)"]

    DAG -->|"Parallel Sub-Funcs"| GEN["Code Generator: Best-of-N / Tiered Model (WF-3 & WF-6)"]
    GEN --> FAST{"Fast Static & Compile Gate (WF-6)"}
    FAST -->|"Syntax / Shape Error"| GEN
    FAST -->|"Clean"| DIFF{"Differential & Property Verify Gate (WF-3)"}

    DIFF -->|"Pass All"| CKPT["Save Checkpoint & Advance DAG"]
    DIFF -->|"Fail"| ISO{"Isolation-First Diagnostic Gate (WF-4)"}

    ISO -->|"Fail Isolated"| C3{"Stagnation Check (WF-4)"}
    C3 -->|"Retry Budget OK"| GEN
    C3 -->|"Stagnated"| C4["Early Choice 4: Human Intervention"]

    ISO -->|"Pass Isolated"| TRACE["DAG Ancestor Traceback Localization (WF-4)"]
    TRACE -->|"Pinpoint Node m"| C2["Auto Choice 2: Rollback to Node m & Mark Stale m+1..k"]
    C2 --> GEN
    TRACE -->|"Unclear"| C4

    CKPT -->|"All DAG Nodes Done"| OPT["Code Optimizer"]
    OPT --> EDA["HLS / RTL Synthesis Tool"]
    EDA --> RTLCK{"RTL Co-Sim & PPA Gate (WF-5)"}
    RTLCK -->|"Equivalence / Syntax Fail"| REF["Back to Code Optimizer or Reflection"]
    REF --> OPT
    RTLCK -->|"PPA Miss & Budget OK"| OPT
    RTLCK -->|"Verified RTL"| OUT["Final Verified RTL Output"]
```

---

## 4. Điểm Giao Tiếp Cần Thống Nhất Với 3 Thành Viên Còn Lại

Vì bạn giữ mảng **Workflow**, bạn chỉ thiết kế khung đồ thị, trạng thái và luật chuyển tiếp như trên — còn nội dung thực thi tại từng trạm sẽ giao cho 3 bạn còn lại qua các hợp đồng giao tiếp rõ ràng:

| Thành phần giao tiếp trong Workflow | Bạn làm **Workflow** quy định điều gì? | Bạn làm **Hook / RAG / Skill** cung cấp gì? |
| :--- | :--- | :--- |
| **Tại `Pre-Coding Ambiguity Gate` (WF-1)** | Quy định trạng thái `BLOCKED_AMBIGUOUS` và luồng tạm dừng/nối lại sau khi có câu trả lời. | **Skill:** Logic phát hiện điểm mập mờ. **RAG:** Truy xuất thêm đoạn Spec bổ sung nếu thiếu. **Hook:** Kiểm tra đủ trường bắt buộc của Contract. |
| **Tại `Fast Gate` & `Checkpoint` (WF-4, WF-6)** | Quy định khi nào rẽ vòng trong (`Fast Retry`) vs vòng ngoài (`Reflection`), và cơ chế lưu/khôi phục state node `m`. | **Hook:** Chạy AST/compiler check, vá code theo symbol (thay `20 *`), lưu/phục hồi file snapshot và dump trace I/O khi fail. |
| **Tại `Differential Gate` & `Traceback` (WF-3, WF-4)** | Quy định luồng `Isolation-First` và thuật toán điều phối rollback/re-verify chuỗi `m..k` khi có `Choice 2`. | **Hook:** Tự chạy test suite & trích snapshot trung gian. **Skill:** Sinh test oracle độc lập & đọc snapshot để kết luận thủ phạm `m`. |
| **Tại `RTL Co-Sim & PPA Gate` (WF-5)** | Quy định ngưỡng lặp `max_ppa_iters` và mũi tên quay ngược từ `HLS Tool` về `Code Optimizer` / `Reflection`. | **RAG:** Kho tài liệu rule EDA. **Hook:** Chạy Verilator/Yosys và parse báo cáo PPA thành JSON. **Skill:** Đọc JSON PPA để đề xuất hướng chỉnh pragma/RTL. |

---

## 5. Tài Liệu Tham Khảo & Lưu Ý arXiv

- **Bài báo gốc:** Zhongzhi Yu et al., *"Spec2RTL-Agent: Automated Hardware Code Generation from Complex Specifications Using LLM Agent Systems"*, arXiv:2506.13905v2, 2025. URL: [https://arxiv.org/abs/2506.13905](https://arxiv.org/abs/2506.13905) | PDF: [https://arxiv.org/pdf/2506.13905.pdf](https://arxiv.org/pdf/2506.13905.pdf).
- **Ghi chú công cụ & Điều khoản arXiv:** Tài liệu được truy xuất qua `literature-search-arxiv`. Vui lòng tham khảo điều khoản API tại [https://info.arxiv.org/help/api/index.html](https://info.arxiv.org/help/api/index.html) và kiểm tra giấy phép riêng của bài báo trước khi sử dụng hoặc phân phối lại.
