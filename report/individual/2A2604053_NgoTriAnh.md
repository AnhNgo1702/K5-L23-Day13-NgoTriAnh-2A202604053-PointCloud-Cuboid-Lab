# Báo cáo Day 13 — Ngô Trí Anh, 2A2604053

## 1. Kết luận trước

Task **D13-2A2604053**, CVAT local trên Windows qua WSL Ubuntu-24.04. Image đang dùng ở lần cấu hình gần nhất là v2.74.1; phiên bản trong About và tên trình duyệt chưa được ghi nhận. Tôi tự vẽ các cuboid; AI hỗ trợ tổng hợp báo cáo theo xác nhận được phép sử dụng AI.

| Frame  | Số hộp | Frame  | Số hộp |
| ------ | -------: | ------ | -------: |
| s01f18 |        8 | s03f20 |       15 |
| s01f43 |       10 | s04f24 |        8 |
| s02f21 |        7 | s04f41 |        6 |
| s02f54 |        5 | s05f18 |        5 |
| s03f05 |        9 | s05f35 |        3 |

Tổng **76 cuboid**: 57 Car, 2 Bus, 1 Truck, 10 Cyclist, 6 Pedestrian. Phiếu tự kiểm hiện có **0/76 hộp có cờ**; điều này không chứng minh mọi nhãn đúng. Frame ít nhất là s05f35, mới có 3 hộp, chưa đạt 5 hộp/frame; chưa đủ thông tin để kết luận do cảnh thưa vật. Xe gần, nhiều điểm dễ xác định biên hơn; vật xa, hướng và kích thước xe hai bánh còn cần xem kỹ.

Thao tác: kéo trái xoay, kéo phải dời, con lăn zoom; xoay Perspective để nhìn cả cảnh từ trên xuống. Chọn Cuboid **Shape**, nháy đúp đặt hộp, chỉnh dài/rộng/yaw ở Top, độ cao/đáy ở Side và Front. Bật **Cuboid orientation**, dùng camera nhận đầu xe và `preview` xem hình chiếu trên 7 camera. Giao diện đã tăng điểm lên 3 pixel, không thay đổi tọa độ dữ liệu.

## 2. Đọc frame (Bước 2)

Ảnh: `t1-s01f18-3d.png`, `t1-s01f18-top.png`, `t1-s01f43-3d.png`, `t1-s01f43-top.png`. Trong hai ảnh top, +y xanh lá hướng chéo lên phải, nên phía trước −y hướng chéo xuống trái; +x đỏ/cam hướng chéo xuống phải. Cần bổ sung chú thích chữ trên ảnh để thể hiện rõ ba hướng.

| Frame  | Mặt đường                                                                                                                        | Vật xa nhất đã gán                                                                | Loại vật   | Phía sau/hai bên; cụm khó đọc                                                                           |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| s01f18 | Vòng quét liên tiếp tạo mặt đường tương đối đều; tham chiếu z ≈ −1,7 m, không coi toàn cảnh phẳng tuyệt đối | Car idx 8, 47,79 m theo phương ngang                                                 | Car, Bus     | Car idx 3–6 và 8 có y > 0, ở phía sau; cụm ven đường dạng cây/cột khó tách chỉ từ điểm      |
| s01f43 | Mặt đường có vòng quét khá liên tục; đáy xe con khoảng −1,77 đến −1,84 m                                            | Cyclist idx 10, 23,26 m; là xa nhất trong nhãn, không phải giới hạn nhìn LiDAR | Car, Cyclist | Car idx 1–2 phía sau; Cyclist có x < 0 phía phải xe; cụm nhỏ ven đường cần camera để phân biệt |

Camera cho biết trực tiếp màu bề mặt, chi tiết ngoại hình giúp phân loại và hình dạng đèn/kính giúp phân biệt đầu–đuôi. LiDAR cung cấp vị trí 3D theo mét, độ cao so với đường và mật độ điểm trên các mặt vật. Camera hiệu chuẩn vẫn hỗ trợ suy luận hình học, nhưng không thay thế phép đo LiDAR.

Tám frame lướt được tổng hợp từ nhãn; chưa có ảnh top lưu để xác nhận góc xoay của từng frame. Trong hệ VF, phía trước luôn là −y.

| Frame  | Phía trước trong hệ VF | Điều cần chú ý                                                                       |
| ------ | -------------------------- | ----------------------------------------------------------------------------------------- |
| s02f21 | −y                        | Có Car, Cyclist, Pedestrian; người idx 7 cao 1,474 m cần xem lại loại người/đáy |
| s02f54 | −y                        | Hai nhóm yaw khoảng 90° và 270°                                                      |
| s03f05 | −y                        | Xe nhiều khoảng cách; idx 8–9 bật occluded; có ảnh điểm lạ                      |
| s03f20 | −y                        | 15 hộp, nhiều loại và nhiều hướng; không áp chung một yaw                       |
| s04f24 | −y                        | Có Cyclist; xe idx 4 ở 33,93 m, yaw 129,3°                                             |
| s04f41 | −y                        | Cyclist idx 4 bật occluded, 75 điểm; có ảnh bóng che                                |
| s05f18 | −y                        | Truck idx 4 dài 10,477 m, rộng 2,825 m; cần kiểm biên                                |
| s05f35 | −y                        | Chỉ 3 Car; cần bổ sung vật gần nếu đủ cơ sở                                     |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`. Ảnh không hiện idx; ghép Car và Cyclist dưới đây là dự kiến theo vị trí, cần kiểm khi chọn hộp trong CVAT.

| Vật                                            | Frame/idx/class đối chiếu      | Hướng và đáy                                                             | l × w × h (m), so bảng 4.3                                                                                    |
| ----------------------------------------------- | --------------------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Xe con gần, giữa ảnh                         | s01f43/3/Car, ghép dự kiến     | yaw 269,1°, phù hợp nhóm cùng chiều; đáy −1,767 m; ground_gap 0,05 m | 4,427 × 1,921 × 1,468; dài/cao phù hợp sedan, rộng hơn 1,90 m khoảng 0,021 m                             |
| Xe buýt                                        | s01f18/1/Bus                      | yaw 270,4°; đáy −1,932 m; ground_gap 0,11 m                               | 10,000 × 2,814 × 3,148; rộng vượt mốc 2,60 m, cần kiểm mặt bên                                         |
| Xe hai bánh có người gần nhất trong nhóm | s01f43/6/Cyclist, ghép dự kiến | yaw 268,0°; đáy −1,318 m; ground_gap 0,17 m                               | 1,606 × 0,856 × 1,682; rộng hơn xe đạp tham chiếu, dài ngắn hơn xe máy tham chiếu; cần kiểm camera |

Ảnh mẫu chủ yếu chứng minh Perspective, chưa đủ để khẳng định từng hộp khớp cả ba hình chiếu. Vòng hiệu chuẩn chưa có ghi chép so sánh với bạn khác nên không kết luận lớp đã chốt điểm nào. Các cụm ven đường hoặc điểm rời chưa rõ loại cần ghi LOW_VISIBILITY/UNCERTAIN_CLASS thay vì đoán; chưa có danh sách vật đã bỏ qua được cung cấp.

## 4. Bốn hiện tượng chất lượng (Bước 4)

Ảnh từ task cá nhân, tên frame đọc trên giao diện. Nguyên nhân là **giả thuyết**.

| Hiện tượng                            | Frame / tên ảnh                  | Quan sát và giả thuyết                                                                                                                                          | Hệ quả khi gán                                                                                                        |
| ---------------------------------------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Bóng che                                | s04f41 / `t4-1-bong-che.png`     | Vùng sau cụm xe hụt điểm so với mặt đường xung quanh; có thể vật gần chắn tia. Cyclist idx 4 bật occluded                                           | Không coi vùng trống là không có vật; bật occluded khi xác nhận bị che, bao phần suy luận có cơ sở       |
| Thưa ở xa                              | s03f05 / `t4-2-thua-o-xa.png`    | Cụm xa ít điểm, khó thấy đủ mặt; có thể do khoảng cách và góc lấy mẫu, kèm che khuất                                                             | Ưu tiên vật rõ; đối chiếu camera, không mở rộng hộp tùy ý theo vài điểm                                  |
| Phản xạ thấp/ít điểm bất thường | s03f20 / `t4-3-phan-xa-thap.png` | Điểm trên xe tiền cảnh tập trung thành dải, nhiều vùng ít điểm. Vật liệu/góc tới có thể ảnh hưởng phản hồi; che khuất cũng là khả năng | Không có thang intensity nên chưa chứng minh phản xạ thấp; dùng mặt còn thấy và camera để suy hình dạng |
| Điểm lạ                               | s03f05 / `t4-4-diem-la.png`      | Cụm sáng rời, cong/đứt đoạn bên phải ảnh; có thể phản xạ nhiều đường hoặc bề mặt chưa nhận diện                                             | Không gán ngay thành xe/người; kiểm góc khác và camera trước khi vẽ                                          |

## 5. Số từ cuboid của tôi (Bước 5)

Nguồn: `submission/D13-2A2604053-bangA.csv` và `submission/D13-2A2604053-tukiem.csv`. Khoảng cách/kích thước tính bằng mét. r tính từ x, y, z đã làm tròn trong CSV.

| Frame/idx/class |       z |     h | z − h/2 | dist_m |      r |     yaw | Nhận xét                                                                            |
| --------------- | ------: | ----: | -------: | -----: | -----: | ------: | ------------------------------------------------------------------------------------- |
| s01f18/2/Car    | −1,035 | 1,493 | −1,7815 |   6,71 |  6,793 | 268,8° | Gần đường −1,7 m; ground_gap 0,05 m                                              |
| s01f18/6/Car    | −1,113 | 1,288 |  −1,757 |  27,35 | 27,371 |  89,3° | Đáy gần đường; ground_gap 0,04 m                                                |
| s01f18/8/Car    | −0,760 | 1,562 |  −1,541 |  47,79 | 47,799 | 268,2° | Cao hơn mốc −1,7 m nhưng ground_gap ≈ 0 m; theo cao độ đường địa phương |

Dòng đầu chênh 0,0005 m do làm tròn; z_bottom xuất sẵn là −1,781 m. Không sửa mọi hộp theo một mức đường cố định.

**Gần/xa nhất:** s03f05 idx 4 Car có dist_m **3,68 m**, r **3,824 m**; s01f18 idx 8 Car có dist_m **47,79 m**, r **47,799 m**. Tất cả tâm hộp trong Bảng A nằm trong 50 m theo phương ngang.

**Kích thước:** Car s01f18 idx 2: 4,845 × 1,977 × 1,493 m. Dài/cao phù hợp sedan, rộng hơn mốc 1,90 m khoảng 0,077 m; cần kiểm loại xe, gương và biên hộp. Pedestrian s03f20 idx 7: 0,897 × 0,639 × 1,745 m, trong khoảng người lớn của bảng 4.3. Cyclist mẫu ở mục 3 chưa hoàn toàn phù hợp một nhóm kích thước tham chiếu; cần đối chiếu camera, không tự kết luận nguyên nhân.

**Hướng:** Car s01f18 idx 2 ở phía trước (y = −5,853 m), yaw **268,8°**, gần 270°. Car s01f18 idx 6 có yaw **89,3°**, gần 90°, phù hợp hướng đối diện nếu camera xác nhận đầu xe. Vị trí trước/sau không tự xác định chiều chuyển động.

Mật độ trên bốn Car cùng frame:

| Frame/idx | dist_m | points_in |
| --------- | -----: | --------: |
| s01f18/2  |   6,71 |      2156 |
| s01f18/3  |  12,21 |       988 |
| s01f18/5  |  25,76 |       197 |
| s01f18/8  |  47,79 |        65 |

Từ 6,71 m đến 25,76 m, khoảng cách tăng **3,84 lần**, số điểm còn **9,14%**, giảm khoảng **10,94 lần**. Xu hướng phù hợp ví dụ slide: khoảng 1968 điểm ở 0–10 m, 718 ở 10–20 m, 214 ở 20–30 m. Đây là các vật khác nhau; góc nhìn, kích thước và che khuất cũng ảnh hưởng số điểm.

**Tự kiểm và sửa:** bản hiện tại có 0 cờ, nhưng s01f43 idx 9 có ground_gap 0,39 m; s01f18 idx 7 thiếu ước lượng ground_gap. Không có cờ không đồng nghĩa đáy đúng. Tôi xác nhận đã làm các phần thao tác bằng tay, nhưng chưa cung cấp lịch sử trước/sau hoặc frame/idx của hai hộp đã sửa sau tự kiểm; cần bổ sung đúng hai ghi chép thực tế này, không suy lịch sử từ bản cuối. Không có cờ nào cần giải trình giữ nguyên trong phiếu hiện tại.

**Đổi kiểm:** chưa có MSSV bạn kiểm chéo và kết quả đối chiếu được cung cấp; chưa ghi nhận hoàn tất. Có thể dùng hai giá trị s01f18 idx 2: dist_m 6,71 m và z_bottom −1,781 m để đối chiếu trên màn hình. Đây là đề xuất kiểm, không phải kết quả đã thực hiện.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Nhãn 3D dùng mét để mô hình học vị trí, kích thước và khoảng cách trong không gian thực, thay vì kích thước ảnh phụ thuộc phối cảnh và camera. Vật thưa điểm cần quy tắc riêng vì phần thấy được không đại diện đầy đủ thể tích thật; cần camera và hình dạng hợp lý để tránh hộp quá nhỏ hoặc suy đoán thiếu căn cứ.

- Công cụ: ChatGPT/Codex.
- Câu hỏi chính: cấu hình CVAT local, tăng kích thước điểm, hướng dẫn yêu cầu bài nộp và hỗ trợ tổng hợp báo cáo. Theo xác nhận của học viên, đã được phép dùng AI viết báo cáo.
- Cách sử dụng: tôi tự gán nhãn và làm thao tác; AI đọc CSV, ảnh minh chứng, tính số liệu, soạn báo cáo, đóng gói và chạy checker. AI không sửa tay CSV và không vẽ hộ cuboid.

Điều còn chưa chắc: đầu–đuôi ở vật thưa điểm, kích thước Cyclist và độ rộng một số xe cần kiểm camera. Ghép ảnh mẫu với idx chưa được xác nhận bằng ảnh thẻ đối tượng. Giả thuyết phản xạ thấp/điểm lạ chưa đủ bằng chứng để khẳng định nguyên nhân. Frame cuối thiếu hai hộp; ảnh top cần chú thích hướng; lịch sử hai hộp sửa và kết quả kiểm chéo cần bổ sung từ ghi chép thật.
