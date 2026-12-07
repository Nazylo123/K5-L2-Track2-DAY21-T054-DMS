# Day 21 · DMS – Nhóm g01 (T054)

Bài nộp lab Day 21: gán nhãn trạng thái và sự kiện tài xế, 50 điểm mốc khuôn mặt, kiểm tra chất lượng và quyết định QC.

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | 2.74.1 (Community, chạy cục bộ trên từng máy; preflight báo WARN vì repo thử trên 2.75, mọi kiểm tra khác PASS) |
| Toolkit | dms_lab 1.1.0 |
| Guideline | dms-lab-v1.1 (`STUDENT_LAB.md` mục 4) |
| Python | 3.12 |
| Gói đề | day21-g01 (manifest `clips.csv`, version `68483fe04394`) |

## Lệnh chạy lại

Chạy từ gốc repo, sau khi giải nén gói `day21-g01` vào `data/`.

```bash
# Chuẩn bị và kiểm môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# Tạo task (mỗi người trên CVAT của mình)
python -m dms_lab create-tasks --clips c1 --apply              # A (c2: B, c3: C)
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # D, bản gán độc lập

# Lần 1
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Sau khi sửa
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# Đồng thuận c1 (bản chính vs bản độc lập)
python -m dms_lab export --replica 2 --out exports/overlap
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# Quyết định QC và phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Từ `submission/`, có thể chạy lại `normalize`, `check` và `compare` trên các ZIP trong `submission/exports/` với manifest trong `submission/manifest/`.

## Phân vai và đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| Nguyễn H.T. Giang – 2A202603112 (A) | Annotator c1, Report | Gán clip g01-c1 và 4 ảnh landmark (gồm ảnh thật c1r mặt nghiêng); sửa các flag c1 (gaze, event cuối clip, thiếu cụm c1r); viết `report.md` |
| Cù Việt Đức – 2A202603042 (B) | Annotator c2, Reviewer | Gán clip g01-c2 và 4 ảnh (gồm ảnh thật c2r kính râm); review flag, điền `qc/review_log.csv`; phân xử bất đồng c1 giữa A và D |
| Nguyễn Văn Hoà – 2A202603139 (C) | Annotator c3, QC | Gán clip g01-c3 và 4 ảnh (gồm ảnh thật c3r biểu cảm); sửa các flag c3; tính lỗi theo tầng, điền `qc/qc_form.csv`, chốt quyết định QC |
| Bùi Lê Đình Văn – 2A202603124 (D) | Annotator độc lập, Data engineer | Gán độc lập c1 và 3 ảnh tổng hợp (`-r2`); gom ZIP, chạy `normalize`/`check`/`compare`; gom `submission/`, commit, tag |

Ghi chú: nhóm có dùng trợ lý AI để hỗ trợ đọc báo cáo flag, soạn nháp `review_log.csv`, phiếu QC và tài liệu này. Toàn bộ nhãn do các thành viên tự gán trên CVAT; quyết định review và QC do thành viên phụ trách kiểm lại trên CVAT.
