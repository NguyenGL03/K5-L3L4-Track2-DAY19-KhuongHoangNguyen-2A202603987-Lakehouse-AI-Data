# Báo cáo cá nhân — Lab 19

> Bản nháp do Codex tổng hợp từ mã và các lần chạy kiểm thử trong workspace. Người nộp cần tự chạy lại, ghi phần xác minh của mình và hoàn thiện bản trình bày theo quy định của Lab 19.

## 1. Thông tin

| Mục | Thông tin |
|---|---|
| Họ và tên | Khương Hoàng Nguyên |
| MSSV | 2A202603987 |
| Commit được nộp | [Điền mã commit chứa code, log và báo cáo] |
| Môi trường kiểm thử | Windows x64, Python 3.11.9, NumPy 2.0.2, pytest 8.4.2 trong `.venv` |

## 2. Tóm tắt cách làm

Lab 19 dùng corpus tổng hợp LogiX-VN để kiểm tra khả năng tái hiện dữ liệu lịch sử và quản lý file qua các phiên bản. Phần triển khai gồm năm milestone chính và S1. Mỗi bài tập tạo kho dữ liệu riêng để việc cập nhật, hết hạn snapshot hoặc dọn file ở một bài không ảnh hưởng kết quả của bài khác. [Mã triển khai](../../lab/src/template.py)

## 3. Kết quả và bằng chứng

Toàn bộ bộ kiểm thử có **35 test đạt**, gồm 8 test core, 2 test stretch, 20 test biên và FROZEN, cùng 5 test kiểm tra tài liệu và cấu hình. `check_frozen.py` xác nhận **17/17 file khóa** khớp bản phát hành. [Log core](../../lab/results/pytest-core.txt) · [Log biên và FROZEN](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt)

### M1 — Time Travel và Run Manifest

`build_run_manifest()` ghi mã lượt chạy, tên bảng, snapshot, model, số chiều, phiên bản prompt và phiên bản index. `run_time_travel_proof()` nạp corpus v1, tính SHA-256 cho nội dung từng chunk và ghi manifest trước khi cập nhật v2 theo `chunk_id`. Sau cập nhật, hàm mở lại manifest từ đĩa để lấy tên bảng và snapshot lịch sử. Nhờ vậy, việc tái hiện đầu vào phụ thuộc vào thông tin đã lưu của lượt chạy.

Snapshot `1001` trả về mức phí COD **1,5%** và đủ **8 hash lịch sử**. Snapshot `1002` trả về **2,0%** và vẫn là snapshot hiện hành sau Time Travel. Cả hai test M1 đạt. [Run manifest](../../lab/results/run_manifest.json) · [Log M1](../../lab/results/pytest-m1.txt)

### M2 — Direct Path và Catalog

`run_direct_vs_catalog_drill()` mở metadata bằng `DirectPathTableReader`, rồi thử thêm cùng một chunk bằng direct path và bằng catalog. Dùng cùng đầu vào giúp quan sát sự khác biệt đến từ đường truy cập. Catalog của engine quản lý con trỏ metadata và kiểm tra phiên bản khi commit.

Direct path đọc **8 dòng** và trả `PermissionError` khi thử ghi. Catalog thêm chunk thử nghiệm, cho **9 dòng** và chuyển snapshot hiện hành từ `1001` sang `1002`. Test M2 đạt. [Log M2](../../lab/results/pytest-m2.txt)

### M3 — Delete-But-Still-There

`run_delete_but_still_there_drill()` ghi `CHUNK-RECALL-01` bằng một lần append riêng. Khi file chỉ chứa chunk cần thu hồi, có thể theo dõi trạng thái của chính file đó bằng `Path.exists()` qua ba giai đoạn.

| Thao tác | Quan sát |
|---|---|
| `logical_delete()` | Snapshot hiện hành ẩn chunk. Snapshot trước xóa vẫn đọc được chunk và file còn trên đĩa. |
| `expire_snapshots(keep_last=1)` | Đọc snapshot trước xóa qua catalog gặp `KeyError`. File vẫn còn trên đĩa. |
| `remove_orphan_files()` | Một file thu hồi bị xóa. Bảng hiện hành vẫn đọc đủ 8 dòng của corpus. |

Cả hai test M3 đạt. [Log core, nhóm M3](../../lab/results/pytest-core.txt)

### M4 — Hash-Keyed Incremental Re-Embed

`reembed_incremental()` lập tập khóa `(chunk_hash, model_id, dimension)` từ các vector đã có và sao chép danh sách kết quả cũ. Hàm bổ sung khóa vào tập ngay sau mỗi lần nhúng để các chunk trùng nội dung trong cùng lượt dùng chung vector. Khóa chứa cả model và số chiều để mỗi cấu hình có bản ghi phù hợp.

Lượt v1 ở 64 chiều gọi embedder **8 lần**. Lượt v2 ở 64 chiều gọi **2 lần** cho nội dung đã đổi. Lượt v2 ở 128 chiều gọi **8 lần** cho cấu hình mới. Kết quả giữ **18 hàng vector**, gồm 10 hàng 64 chiều và 8 hàng 128 chiều. Cả hai test M4 đạt. [Log core, nhóm M4](../../lab/results/pytest-core.txt)

### M5 — Partition Pruning

`run_partition_pruning_drill()` nhóm corpus theo bưu cục, ghi mỗi nhóm vào một file và dùng `bucket(4, depot_id)` cùng `truncate(2, region)`. Việc gom các dòng cùng bưu cục vào một file giúp bản tóm tắt phân vùng trong manifest đủ cụ thể để bỏ qua file trước khi đọc dữ liệu. Sau khi chọn file, engine vẫn áp dụng điều kiện lọc lên từng dòng.

Trong 4 file, bộ lọc vùng `HN` đọc **2 file**. Khi lọc thêm `HN-CG`, engine chỉ đọc **1 file**, bỏ qua **3 file** và trả đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`. Test M5 đạt. [Log core, nhóm M5](../../lab/results/pytest-core.txt)

### Stretch S1 — Nâng định dạng v2 lên v3

`run_v2_to_v3_upgrade_drill()` tạo snapshot đầu ở v2, nâng metadata lên v3 rồi xóa `CHUNK-SLA-04B`. Đọc hai snapshot theo ID cho thấy thao tác xóa chỉ tác động đến phiên bản mới. Snapshot v2 có **8 dòng** và snapshot v3 có **7 dòng**. Tệp `puffin/dv-*.json` ghi đúng `_row_id` `8` của chunk đã xóa, trỏ tới file dữ liệu gốc, và 7 dòng còn lại giữ nguyên `_row_id`. Cả hai test stretch đạt. [Log stretch](../../lab/results/pytest-stretch.txt)

## 4. Quyết định kỹ thuật

Ở M4, việc ghép hash nội dung, model và số chiều vào cùng một khóa cho phép dùng lại vector khi chỉ thay metadata và tính vector mới khi đổi nội dung hoặc cấu hình. Giữ cả các bản ghi cũ làm tăng số hàng lưu trữ, đổi lại hai cấu hình có thể cùng phục vụ trong giai đoạn chuyển đổi. Khi truy vấn một cấu hình cụ thể cần lọc theo model và số chiều tương ứng.

Kết quả được đo trên engine mô phỏng dùng JSON cho metadata và JSONL cho dữ liệu. Bucket của engine dùng MD5, embedder tạo vector xác định từ hash và S1 dùng JSON để mô phỏng deletion vector. Các phép kiểm chứng tập trung vào phiên bản dữ liệu, số lần tính vector và hành vi đọc ghi trong lab. [Phạm vi mô phỏng](../../docs/references/README.md)

## 5. Khó khăn và cách xử lý

Lần chạy M1 đầu tiên, fixture `tmp_path` gặp `PermissionError: [WinError 5]` khi truy cập thư mục tạm mặc định của pytest trên Windows. Chạy lại trong cùng `.venv` với `--basetemp` trỏ vào thư mục riêng trong workspace xử lý được lỗi. Các lệnh dưới đây dùng thư mục mới cho mỗi nhóm test. [Hướng dẫn thực hành](../../docs/student_guide.md)

```powershell
$py = '.\.venv\Scripts\python.exe'
$testTemp = Join-Path (Resolve-Path .venv).Path ('pytest-lab19-' + [guid]::NewGuid().ToString('N'))
& $py lab/tools/check_frozen.py
& $py lab/tools/test_lab.py lab/tests/autograder -m 'not stretch' -q --basetemp "${testTemp}-core"
& $py lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q --basetemp "${testTemp}-edge"
& $py lab/tools/test_lab.py lab/tests/autograder -m stretch -q --basetemp "${testTemp}-stretch"
```

## 6. Tự đánh giá và sử dụng AI

Kết quả kỹ thuật ở mục 3 đáp ứng các hành vi mô tả cho M1–M5, gồm ba mục bắt buộc M1, M3 và M4. S1 có hai test đạt và bằng chứng cho snapshot, row ID và sidecar. Điểm core trên 100 và điểm stretch trên 5 do TA xác nhận dựa trên code, bằng chứng và phần giải thích. [Rubric Lab 19](../../docs/RUBRIC.md)

**Phạm vi AI hỗ trợ.** Codex chuẩn bị môi trường, triển khai M1–M5 và S1, chạy các lệnh kiểm thử để thu log thật. [Quy định sử dụng AI](../../docs/RULES.md)


## 7. Tài liệu tham khảo

- [Đề bài và tiêu chí hoàn thành từng milestone](../../docs/exercises.md)
- [Hướng dẫn triển khai và lưu bằng chứng](../../docs/student_guide.md)
- [Engine mô phỏng được cấp](../../lab/src/lakehouse_engine.py)
- [SQL tham khảo về Time Travel và Iceberg](../../docs/references/duckdb/iceberg_duckdb_reference.sql)
