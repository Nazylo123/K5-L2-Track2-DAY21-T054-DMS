# Báo cáo Day 21 · DMS – Nhóm g01

## 1. Dữ liệu và phạm vi

- 3 clip tổng hợp 16 s, 30 fps, 480 frame mỗi clip: c1 (mệt mỏi, RGB), c2 (mất tập trung, ảnh xám mô phỏng, không phải NIR), c3 (bị che, RGB).
- 12 ảnh landmark: 9 ảnh tổng hợp (3 mỗi clip) và 3 ảnh thật LaPa (c1r mặt nghiêng, c2r kính râm, c3r há miệng/biểu cảm). Ảnh LaPa chỉ dùng trong lab, không đưa vào bài nộp.
- Quyền dữ liệu: `perm-synth-0001` (CC0-synthetic) và `lapa-licence-teaching`. Mỗi ZIP chỉ chứa nhãn, không kèm ảnh.
- Mẫu kiểm: toàn bộ lô, gồm 1440 frame state, 600 điểm landmark (12 mặt × 50) và các sự kiện.

## 2. Ca khó và cách xử lý

| Ca | Xử lý theo guideline |
|---|---|
| Nháy một mắt (c1 khoảng frame 140–147, c3 164–177) | `eye_left`/`eye_right` ghi đúng trạng thái nhìn thấy; `eye = unknown`, `review_reason = asymmetric`, tích `can_review` |
| Nhắm mắt vừa đủ ngưỡng (c1 18–33, 278–293: 16 frame) | Event `eyes_closed` = true từ frame đầu, false ở end+1 |
| Nhắm mắt 15 frame (c3 15–29) | State vẫn `closed`, event = false vì chưa đủ 16 frame |
| Nhắm mắt chạm cuối clip (c1 468–479: 12 frame) | Event = true + `review_reason = partial_event`; công cụ ghi pending, không tính positive |
| Khẩu trang (c3 70–99), kính râm (c3 217–246) | Event không quan sát được → `unknown` + `review_reason = occlusion` |
| Miệng mấp máy nhanh qua từng frame (c1) | `mouth = talk` cho cả đoạn, không phải yawn |
| Mặt nghiêng (c1r) | Không bỏ cụm; điểm phía má khuất đặt `occluded`/`outside` + `visibility_reason` |
| Kính râm (c2r) | Mắt và lông mày bị gọng che: `outside` + `sunglasses` |
| Mắt nhắm trên ảnh landmark | Mi trên và mi dưới đặt trùng nhau, vẫn `visible` |

## 3. Kết quả kiểm tra trước và sau khi sửa

| | before | after |
|---|---:|---:|
| Tổng flag | 24 | 8 |
| blocker | 0 | 0 |
| error | 15 | **0** |
| review | 9 | 8 (đều đã xem: false_positive) |

Lỗi chính ở lần 1 và cách sửa:

- **c1**: bỏ `gaze = unknown` gần cả clip mà không có lý do (quên điền gaze, 472 frame); thiếu event nhắm mắt ở cuối clip; ảnh f00143 chưa gộp group; ảnh c1r thiếu 3 cụm (`longmaytrai`, `longmayphai`, `matphai`).
- **c2**: chỉ có 4 flag review ở ảnh c2r (kính râm), được xác nhận là nhãn đúng.
- **c3**: sai quy tắc tổng hợp `eye` (3 đoạn); event 15 frame dưới ngưỡng; `yawn_event` mâu thuẫn với `mouth` (282–311); unknown thiếu lý do ở đoạn khẩu trang và kính râm; thiếu `can_review` ở đoạn blur; 4 ảnh chưa gộp group.

Một bài học chung: trên track CVAT, mỗi keyframe lưu riêng giá trị mọi thuộc tính. Sửa event ở frame đầu đoạn chưa đủ, phải sửa cả các keyframe nằm giữa đoạn. Lỗi này xuất hiện nhiều lần ở cả bản chính và bản độc lập.

## 4. Quyết định QC theo tầng

Mẫu số tách riêng từng tầng, không cộng.

| Tầng | Mẫu số | Lỗi xác nhận before | Tỉ lệ | Lỗi xác nhận after | Tỉ lệ |
|---|---:|---:|---:|---:|---:|
| A_state_frames | 1440 frame | 559 | 38,8 % | 0 | 0 % |
| A_landmark_points | 600 điểm | 300 | 50,0 % | 0 | 0 % |
| B_events | 5 / 4 sự kiện | 3 | 60,0 % | 0 | 0 % |

- **Before: Rework (batch)**, vì cả 3 tầng vượt 10 %.
- **After: Release**, vì mọi tầng ≤ 5 %, không còn lỗi nghiêm trọng chưa phân xử, review đã xong.

Quy ước đếm: state tính số frame có ít nhất một lỗi đã xác nhận; landmark tính cả 50 điểm của mặt khi lỗi là cấu trúc (thiếu cụm, sai group); event tính số sự kiện sai hoặc bị bỏ sót. Lỗi gaze ở c1 là một lỗi gốc sinh 2 flag, đếm một lần.

## 5. Đồng thuận và phân xử (c1)

So bản chính (A, sau sửa) với bản gán độc lập (D) trên c1 và 3 ảnh tổng hợp, `compare --intersect`:

| Hạng mục | Kết quả |
|---|---|
| Event | TP 2, FP 0, FN 0, F1 = 1,0; ranh giới trùng tuyệt đối (tIoU 1,0, lệch 0 frame); đoạn cuối clip pending ở cả hai bản |
| `mouth`, `head`, `gaze`, event theo frame | đồng thuận 100 % |
| `eye_left` / `eye_right` / `eye` | đồng thuận 94,2 % / 94,2 % / 94,1 %; Cohen's kappa 0,84 / 0,83 / 0,83 |
| Landmark | 149/150 điểm trong dung sai; 1 điểm lệch ở ảnh f00143; NME 0,0075; trạng thái điểm khớp 100 % |
| Tỉ lệ frame có bất kỳ khác biệt | 10 % (48/480 frame) |

Bất đồng gồm 2 đoạn mắt trọn vẹn, mỗi đoạn 14 frame, cả `eye_left`, `eye_right` và `eye` cùng khác: frame 2–15 (A `open`, D `closed`) và frame 216–229 (A `open`, D `half`). Cả hai đoạn đều ngắn hơn 16 frame nên không ảnh hưởng event. 20 frame còn lại là `gaze`: frame 140–147 (lúc nháy một mắt) và 468–479 (lúc nhắm mắt cuối clip), A để `unknown` kèm lý do, D ghi `road`. Landmark: điểm 13 (chóp mũi, cụm `songmui`) ở ảnh f00143 lệch 5,8 px theo trục dọc, vừa vượt dung sai 5 px.

**Phân xử (B):** so trực tiếp từng đoạn trên video c1 với frame 0 (mắt mở to làm mốc).

| Đoạn | A (bản chính) | D (bản độc lập) | Quan sát trên video | Kết luận |
|---|---|---|---|---|
| eye 2–15 | open | closed | Mắt mở to như frame 0 suốt đoạn; mắt chỉ bắt đầu khép từ frame 16 | **A đúng**, D gán sai |
| eye 216–229 | open | half | Mắt mở to; mắt chỉ khép từ frame 230 | **A đúng**, D gán sai |
| gaze 140–147, 468–479 | unknown + lý do | road | Một hoặc hai mắt nhắm, không xác định được hướng nhìn | **A chấp nhận được** (unknown có review_reason), D không sai quy tắc |
| Điểm 13 `songmui`, f00143 | (321, 284) | (321, 278) | Điểm 13 là chóp mũi, tức đầu dưới đường sống mũi; vị trí của A nằm đúng đầu đường, của D cao hơn khoảng 6 px | **A đúng** |

Kết luận: bản chính (A) đúng ở mọi chỗ bất đồng, nên được giữ làm reference và không phải sửa; `qc_input_after.yaml` giữ 0 lỗi xác nhận. Hai đoạn sai của D đều dài đúng 14 frame và nằm ngay trước một lần khép mắt thật (16 và 230), nhiều khả năng do D đặt keyframe sớm hơn frame bắt đầu thật rồi giá trị bị giữ qua các frame trước đó. Đây là lỗi thao tác keyframe, cùng loại với lỗi đã gặp khi sửa event.

## 6. Hạn chế

- Checker chỉ kiểm quy tắc, không có gold, nên `accuracy: not_evaluated`. Tỉ lệ lỗi sau sửa bằng 0 nghĩa là không còn vi phạm quy tắc đã biết, không có nghĩa nhãn đúng tuyệt đối. Ví dụ: một frame chuyển tiếp ghi `open` thay vì `half` không vi phạm quy tắc nào nên checker không bắt được, chỉ lộ ra qua so sánh đồng thuận.
- Đồng thuận chỉ đo trên 1 clip và 3 ảnh tổng hợp; c2, c3 và cả 3 ảnh thật chỉ có một người gán.
- Ngưỡng mắt half/closed (20 % / 80 %) khó áp dụng chính xác ở các frame chuyển tiếp; đây là nguồn bất đồng chính.
- Dữ liệu tổng hợp (nhân vật hoạt hình, ảnh xám mô phỏng) không đại diện cho camera NIR thật trong xe; ảnh LaPa không phải ảnh trong cabin.
- Quy ước đếm lỗi landmark theo cả mặt khi lỗi cấu trúc làm tỉ lệ before cao hơn so với đếm từng điểm.
- CVAT chạy bản 2.74.1, khác bản 2.75 mà repo đã thử; preflight không báo lỗi chức năng.
