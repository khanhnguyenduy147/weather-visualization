# Báo cáo Trực quan hóa Dữ liệu Khí hậu & Thủy văn

> **Tác giả:** khanhnd  
> **Môn học:** Data Visualization  
> **Ngày:** 2026-05-30

---

## 1. Tổng quan

Báo cáo này mô tả quá trình tiền xử lý dữ liệu, lý do lựa chọn từng loại biểu đồ, và các nhận xét khoa học rút ra từ bốn hình ảnh trực quan hóa được tạo ra bởi script `src/create_visualizations.py`. Ba bộ dữ liệu thực tế được sử dụng:

| File | Nguồn | Phạm vi thời gian |
|---|---|---|
| `weather_data.csv` | mosaicData (R) | 2016–2017, nhiều thành phố |
| `global_temp.csv` | NASA GISTEMP v4 | 1880–2025, toàn cầu |
| `minnesota_weather.csv` | agridat (R) | 1927–1936, 6 địa điểm MN |

---

## 2. Tiền xử lý dữ liệu

### 2.1 `weather_data.csv`

- **Đọc thẳng** bằng `pd.read_csv()` — dữ liệu đã tương đối sạch.
- Cột `precip` (lượng mưa) chứa giá trị chuỗi ký tự như `"T"` (trace — lượng mưa vết). Xử lý bằng `pd.to_numeric(..., errors='coerce')` để ép kiểu số, sau đó `fillna(0.0)` — các giá trị vết được quy về 0 để có thể mã hóa kích thước điểm.
- Cột `month` được trích xuất từ cột ngày (hoặc đã có sẵn) để nhóm dữ liệu theo tháng lịch.
- Nhiệt độ giữ nguyên đơn vị gốc **°F** (nguồn dữ liệu WeatherUnderground).

### 2.2 `global_temp.csv`

- File gốc của NASA có **một dòng tiêu đề mô tả** ở đầu → `skiprows=1` khi đọc.
- Các ô dữ liệu thiếu được mã hóa bằng chuỗi `"***"` → thay bằng `pd.NA` rồi ép toàn bộ cột tháng về kiểu số bằng `pd.to_numeric(..., errors='coerce')`.
- Chuyển từ định dạng **wide** (mỗi tháng một cột) sang **long** bằng `pd.melt()`, sau đó pivot lại thành ma trận **Năm × Tháng** để heatmap có thể vẽ trực tiếp.
- Các tháng được ánh xạ sang số nguyên 1–12 để đảm bảo **sắp xếp đúng thứ tự lịch**, tránh sắp xếp theo bảng chữ cái.

### 2.3 `minnesota_weather.csv`

- Đọc thẳng; hai cột `year` và `mo` (tháng dạng số nguyên) được ghép thành cột `date` kiểu `datetime` bằng `pd.to_datetime(year + "-" + mo + "-01")`.
- Cột `date` đóng vai trò trục thời gian liên tục cho biểu đồ đường — seaborn tự động nhận dạng và định dạng nhãn trục theo năm.
- Không có bước lọc ngoại lệ vì khoảng trống dữ liệu (Duluth tháng 12/1931) được giữ nguyên để thể hiện trung thực tình trạng dữ liệu.

---

## 3. Các biểu đồ và phân tích

### 3.1 Heatmap — Nhiệt độ trung bình hàng tháng theo thành phố

![A](output/weather_heatmap.png)

**Lý do chọn Heatmap:**  
Heatmap là lựa chọn tự nhiên khi cần so sánh một biến số định lượng (nhiệt độ) trên **hai trục phân loại** (thành phố × tháng). Người đọc có thể quét mắt theo hàng để thấy biên độ dao động theo mùa của một thành phố, hoặc quét theo cột để so sánh nhiều thành phố trong cùng một tháng — điều mà biểu đồ đường hay cột khó làm gọn trong một khung hình.

**Nhận xét khoa học:**

- **Biên độ nhiệt theo mùa:** Bắc Kinh (25 °F tháng 1 → 81 °F tháng 7, biên độ ~56 °F) và Chicago (~27 °F → ~75 °F, biên độ ~48 °F) thể hiện đặc trưng khí hậu **lục địa** điển hình — mùa đông rất lạnh, mùa hè rất nóng.
- **Khí hậu ổn định:** San Diego dao động chỉ khoảng 15 °F trong cả năm (59–73 °F), phản ánh **khí hậu Địa Trung Hải** ven biển ôn hòa. Auckland cũng ổn định (52–70 °F) nhưng chu kỳ mùa **đảo ngược** so với Bắc bán cầu — ấm vào tháng 1–2 và mát vào tháng 6–7.
- **Khí hậu nhiệt đới:** Mumbai luôn trên 74 °F quanh năm, đỉnh nhiệt vào tháng 5 (~87 °F) trước mùa mưa gió mùa, sau đó hạ nhiệt nhẹ vào tháng 7–8 do mây che phủ và mưa làm giảm bức xạ mặt trời.
- **Thông điệp truyền tải:** Chỉ một biểu đồ đã cho thấy ngay lập tức **năm vùng khí hậu khác nhau** — nhiệt đới, lục địa, cận nhiệt đới ven biển, ôn đới hải dương và ôn đới lục địa — mà không cần đọc bất kỳ bảng số nào.

---

### 3.2 Scatter Plot — Nhiệt độ vs Độ ẩm, kích thước = Lượng mưa
![B](output/weather_scatter.png)
**Lý do chọn Scatter Plot:**  
Biểu đồ phân tán cho phép mã hóa **ba biến liên tục** trong một khung hình duy nhất: nhiệt độ (trục Y), độ ẩm (trục X) và lượng mưa (kích thước điểm), đồng thời dùng màu sắc để phân biệt thành phố. Đây là cách hiệu quả để kiểm tra **tương quan đa chiều** và phát hiện cụm dữ liệu theo vùng khí hậu — điều mà heatmap hay biểu đồ đường không làm được với cùng mức độ chi tiết.

**Nhận xét khoa học:**

- **Cụm khí hậu rõ rệt:** Mumbai (cam) chiếm góc phần tư trên-phải (nhiệt độ cao, độ ẩm cao), trong khi Bắc Kinh (xanh lá) trải dài dọc trục Y từ dưới lên trên tương ứng với sự thay đổi nhiệt độ mạnh theo mùa, đồng thời có độ ẩm thấp vào các tháng lạnh.
- **Ngày mưa lớn:** Các điểm kích thước lớn (lượng mưa cao) tập trung chủ yếu ở **độ ẩm > 70%**, xác nhận rằng mưa có xu hướng xảy ra khi không khí đã bão hòa — phù hợp với lý thuyết khí tượng cơ bản.
- **San Diego (tím) và Auckland (xanh dương):** Phân bố trải rộng theo độ ẩm nhưng tập trung ở dải nhiệt độ hẹp, minh họa tính **ôn hòa** của hai thành phố này.
- **Hạn chế cần lưu ý:** Khi nhiều điểm chồng lên nhau (overplotting) ở vùng độ ẩm cao, alpha=0.65 giúp nhìn thấy mật độ nhưng vẫn khó phân biệt chính xác từng điểm — một cải tiến tiềm năng là dùng biểu đồ mật độ (KDE) song song.
- **Thông điệp truyền tải:** Người xem thấy ngay rằng **Mumbai và Auckland mưa nhiều hơn và ẩm hơn**, trong khi Bắc Kinh và Chicago có những ngày khô lạnh đặc trưng ở góc dưới-trái của biểu đồ.

---

### 3.3 Heatmap — Dị thường nhiệt độ toàn cầu NASA GISTEMP (1880–2025)
![C](output/global_temp_heatmap.png)
**Lý do chọn Heatmap:**  
Với ~1.740 điểm dữ liệu (145 năm × 12 tháng), heatmap là công cụ duy nhất có thể hiển thị **toàn bộ chuỗi thời gian** trong một hình ảnh mà vẫn đọc được xu hướng. Biểu đồ đường sẽ quá rối, còn bảng số hoàn toàn không thể hiện xu hướng thị giác.

**Nhận xét khoa học:**

- **Xu hướng ấm lên rõ ràng:** Biểu đồ cho thấy sự chuyển dịch màu sắc từ **xanh lam (lạnh hơn chuẩn)** ở nửa trên (thập niên 1880–1940) sang **đỏ (ấm hơn chuẩn)** ở nửa dưới (từ thập niên 1980 trở đi). Đây là minh chứng trực quan nhất cho **hiện tượng ấm lên toàn cầu**.
- **Điểm ngoặt:** Giai đoạn **1940–1970** là vùng trung gian (màu nhạt, gần trung tính) — phù hợp với ghi nhận khoa học rằng tốc độ ấm lên chậm lại tạm thời trong giai đoạn này do aerosol công nghiệp.
- **Những năm kỷ lục:** Hàng 2016 và 2020 nổi bật với màu đỏ đậm nhất trên toàn bộ biểu đồ, đặc biệt các tháng đầu năm — tương ứng với các sự kiện **El Niño mạnh** và là những năm nóng nhất trong lịch sử đo đạc.
- **Cấu trúc mùa vụ:** Nhìn theo chiều ngang (cột tháng), có thể nhận thấy rằng trong các thập kỷ gần đây, **tháng 1–3 và tháng 11–12** thường có dị thường cao hơn các tháng giữa năm — gợi ý rằng các tháng đông ấm lên nhanh hơn mùa hè, một đặc điểm được xác nhận trong nhiều nghiên cứu khí hậu.
- **Dữ liệu thiếu:** Một số ô ở góc trên-trái (thập niên 1880) màu nhạt hoặc trống — phản ánh mạng lưới quan trắc còn thưa thớt trong thế kỷ XIX.
- **Thông điệp truyền tải:** Bất kỳ người xem nào, dù không có nền tảng khoa học, cũng có thể **đọc ra xu hướng ấm lên** chỉ trong vài giây bằng cách quan sát sự thay đổi màu sắc từ trên xuống dưới.

---

### 3.4 Line Chart — Lượng mưa hàng tháng theo địa điểm Minnesota (1927–1936)
![AA](output/minnesota_precip_line.png)
**Lý do chọn Line Chart:**  
Biểu đồ đường là lựa chọn chuẩn mực cho **dữ liệu chuỗi thời gian liên tục** với nhiều nhóm (site). Nó nhấn mạnh tính liên tục và cho phép người đọc theo dõi từng địa điểm theo thời gian, đồng thời so sánh **chênh lệch giữa các địa điểm** tại bất kỳ thời điểm nào.

**Nhận xét khoa học:**

- **Tính mùa vụ rõ ràng:** Tất cả sáu địa điểm đều có các **đỉnh mưa lặp lại** vào mùa hè (tháng 6–8) hàng năm, phản ánh khí hậu lục địa ẩm của vùng Trung Tây nước Mỹ — mưa tập trung vào mùa sinh trưởng.
- **Sự kiện cực đoan:** Đỉnh ~10 inch của Waseca vào khoảng giữa năm 1935 là điểm ngoại lệ nổi bật — có thể là sự kiện mưa lũ cục bộ. Tương tự, đỉnh ~8 inch của StPaul năm 1933 và Duluth năm 1928 cho thấy **tính biến động cao** của lượng mưa ngay cả giữa các địa điểm gần nhau trong cùng một bang.
- **Dữ liệu thiếu:** Khoảng trống ngắn trên đường Duluth (tháng 12/1931) được thể hiện tự nhiên bằng **đứt đoạn đường** — seaborn không nối điểm qua NaN — đây là cách xử lý trung thực hơn so với nội suy.
- **Chênh lệch giữa các địa điểm:** Waseca và StPaul nhìn chung có lượng mưa cao hơn và biến động mạnh hơn; Crookston và Morris (phía Tây-Bắc Minnesota, khí hậu khô hơn) có xu hướng thấp hơn — phù hợp với gradient mưa Đông-Tây của Minnesota.
- **Thông điệp truyền tải:** Biểu đồ này đặt câu hỏi nghiên cứu quan trọng cho nông nghiệp: **liệu năng suất lúa mạch có tương quan với các đỉnh mưa mùa hè không?** — gợi mở hướng phân tích tiếp theo bằng cách join với bộ dữ liệu `minnesota.barley.yield`.

---

## 4. Ý tưởng mở rộng

Dưới đây là các hướng cải tiến nếu tiếp tục phát triển dự án:

**Về kỹ thuật trực quan hóa:**
- Thêm **đường xu hướng (regression line)** vào scatter plot để định lượng hóa mối tương quan nhiệt độ–độ ẩm.
- Chuyển đổi heatmap GISTEMP sang **biểu đồ chuỗi thời gian tương tác** bằng Plotly để người dùng có thể zoom vào từng thập kỷ.
- Dùng **facet grid** cho Minnesota để tách riêng mỗi địa điểm, giúp theo dõi tính mùa vụ rõ hơn mà không bị các đường chồng chéo.

**Về phân tích dữ liệu:**
- Chuẩn hóa nhiệt độ về °C để so sánh trực tiếp dữ liệu thành phố với dị thường GISTEMP.
- Phân tích **tương quan Pearson** giữa lượng mưa và năng suất lúa mạch bằng cách join `minnesota_weather` với `minnesota.barley.yield`.
- Áp dụng **phân tích PCA hoặc clustering** trên ma trận dị thường GISTEMP để nhóm các năm có hình thái nhiệt tương đồng.

**Về trình bày:**
- Xây dựng **dashboard web** bằng Streamlit hoặc Dash để kết hợp cả bốn biểu đồ và cho phép lọc tương tác theo thành phố, năm, mùa.

---

## 5. Kết luận

Bốn biểu đồ được tạo ra minh họa hiệu quả các kỹ thuật trực quan hóa đa chiều:

- **Heatmap** phù hợp nhất để tổng hợp hai chiều phân loại và một chiều định lượng trong không gian nhỏ.
- **Scatter plot** là công cụ tốt nhất để khám phá tương quan giữa ba biến liên tục đồng thời.
- **Line chart** truyền tải xu hướng thời gian và cho phép so sánh nhiều nhóm một cách tự nhiên.

Kết hợp lại, ba bộ dữ liệu và bốn biểu đồ cung cấp cái nhìn đa tầng về khí hậu — từ **quan trắc hàng ngày** của một vài thành phố, qua **tóm tắt khu vực** trong một thập kỷ, đến **xu hướng toàn cầu** hơn một thế kỷ.

---

*— khanhnd*
