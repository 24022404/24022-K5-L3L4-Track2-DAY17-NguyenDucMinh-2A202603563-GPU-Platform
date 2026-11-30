# Code thực hành · Lab 17

Chạy lệnh từ **root repo**, nơi có `run.py`. Bài này giữ code tại `lab/` để tương thích benchmark, import Python và các đường dẫn đã khóa trong `FROZEN.sha256`. Thư mục `src/` là bản đồ dẫn đến starter hiện có; không sao chép code sang đây để tạo một bản thực thi khác.

## File bắt đầu chạy và cách chạy

Entry point: [run.py](../run.py). Xem các nhóm lệnh bằng `python run.py --help`; theo thứ tự trong [CHECKPOINTS.md](../CHECKPOINTS.md).

```bash
python run.py check local
python run.py status
```

S1 chạy trên môi trường GPU theo [hướng dẫn chuẩn bị](../docs/setup.md); S2 và S3 chạy trên laptop. Starter có lỗi cố ý và các hàm chưa viết, vì vậy một số phép đo S2 sẽ thất bại trước khi bạn hoàn thành bài.

## Input

- `submission/student.txt`: một dòng MSSV, dùng cùng giá trị ở mọi môi trường trước khi đo.
- `data/cifar10k.npz`: dữ liệu do `python run.py s1 data` tạo.
- `submission/s2/predictions.yaml`: dự đoán tự viết, lưu và commit trước matrix.
- `results/s1.json`: throughput/cold start từ S1 cho S2/S3; fixture chỉ dùng theo quy định dự phòng.
- `submission/s3/design.yaml` và `manifests/`: thiết kế tự viết, checker dùng thêm `results/s1.json` và `results/s2.json`.

## Output

Lệnh kiểm tra sinh `results/env.json`, `results/local.json`. Benchmark và phép đo sinh `results/s1/`, `results/s2/`; lệnh export sinh `results/s1.json`, `results/s2.json`. `python run.py grade` sinh `results/score_public.json`, là điểm ước tính phần script. Giữ nguyên số đo do lệnh sinh ra; kết quả có lỗi là bằng chứng để đọc và sửa starter, không sửa JSON để che lỗi.

## File học viên được sửa

- CP2: [lab/s1/pipeline.py](../lab/s1/pipeline.py), giữ tên hàm theo contract trong docstring.
- CP3: [lab/s2/executors.py](../lab/s2/executors.py), [lab/s2/demo_spawn.py](../lab/s2/demo_spawn.py), giữ start method `spawn`.
- CP4: [lab/s2/shard.py](../lab/s2/shard.py), hàm `policy_queue` trong [lab/s2/policy.py](../lab/s2/policy.py); giữ policy CPU làm mốc so sánh.
- CP1–CP5: tạo các file của mình trong `submission/` và `report/individual/`. Dùng mẫu trong `templates/` làm điểm bắt đầu.

Các file khác trong hạ tầng chạy/chấm được cung cấp sẵn. Không chỉnh `run.py`, benchmark, workload, checker hoặc grader để thay đổi cách đo/chấm; danh sách kiểm hash nằm trong [FROZEN.sha256](../FROZEN.sha256). Thử thách bổ sung để trong `submission/yolox/` hoặc tài liệu bằng chứng riêng theo [RUBRIC.md](../RUBRIC.md).
