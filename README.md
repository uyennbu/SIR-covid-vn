# SIR-covid-vn

Dự án mô phỏng, phân tích mô hình SIRF và kết hợp với dữ liệu covid-19 tại Việt Nam. Tài liệu tham khảo chính và dữ liệu có tại nootebook Kaggle [COVID-19 data with SIR model](https://www.kaggle.com/code/lisphilar/covid-19-data-with-sir-model) và thư viện [covsirphy](https://pypi.org/project/covsirphy/). Riêng phần thống kê CUSUM do nhóm tự tìm hiểu và không có trong thư viện.

## Cấu trúc thư mục

```text
SIR-covid-vn/
├── data/
│   ├── jhu_vietnam (1).csv              # Dữ liệu chuỗi thời gian COVID-19 Việt Nam (JHU)
│   ├── total_vietnam (1).csv            # Dữ liệu tổng hợp COVID-19 Việt Nam
│   └── cache/
│       └── wbdata_population_pyramid.csv # Bộ nhớ đệm tháp dân số
├── notebook/
│   ├── sir-covid-vn.ipynb               # Phân tích COVID-19 Việt Nam bằng SIR-F & S-R Plane
│   ├── impact_on_params.ipynb           # Mô phỏng tác động của phong tỏa & thuốc lên tham số SIR-F
│   ├── cumsum_simulation.ipynb          # Thực nghiệm phát hiện điểm chuyển pha trên dữ liệu mô phỏng
│   └── cumsum_covid.ipynb               # Phát hiện điểm chuyển pha trên dữ liệu COVID-19 Việt Nam
└── report/                              # Báo cáo và side
```

## Tổng quan các notebook

| Notebook | Nội dung chính | Dữ liệu sử dụng | Cần Internet lần đầu? |
| :--- | :--- | :--- | :--- |
| `notebook/sir-covid-vn.ipynb` | Mô phỏng SIR-F, phân chia pha trên mặt phẳng S-R và ước lượng tham số cho dữ liệu Việt Nam (07/02/2020 – 08/03/2023) | `data/jhu_vietnam (1).csv`, `data/total_vietnam (1).csv` | Có (tải `CovsirPhy 2.24.0` & gói phụ thuộc) |
| `notebook/impact_on_params.ipynb` | Đánh giá tác động của biện pháp phong tỏa ($\beta$) và thuốc điều trị ($\gamma, \alpha_2$) | Dữ liệu giả định (`ExampleData`) & `data/cache/` | Có (tải `CovsirPhy 2.24.0` & gói phụ thuộc) |
| `notebook/cumsum_simulation.ipynb` | So sánh 4 phương pháp phát hiện điểm chuyển pha trên dữ liệu SIR-F mô phỏng (60 pha, 10/20/40 pha, nhiễu 0%/5%/12%) | Tự sinh trong notebook | Không (chỉ dùng `numpy`, `pandas`, `matplotlib`) |
| `notebook/cumsum_covid.ipynb` | Chạy 5 phương pháp phát hiện điểm chuyển pha trên dữ liệu Việt Nam, so sánh `RMSLE(I)` và diễn biến tham số với `CovsirPhy` | `data/jhu_vietnam (1).csv`, `data/total_vietnam (1).csv` | Có (tải `CovsirPhy 2.24.0` & gói phụ thuộc) |

---

## Hướng dẫn chạy trên máy cục bộ (Local)

### 1. Yêu cầu môi trường
- **Python 3.12** (các cell bootstrap trong notebook đã được cấu hình sẵn để tương thích Python 3.12).
- `pip` và Jupyter (`jupyterlab`, `notebook`, hoặc mở trực tiếp trong **VS Code** với extension *Jupyter*).

### 2. Tạo môi trường ảo và cài đặt gói cơ bản

Từ thư mục gốc `SIR-covid-vn/`:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Trên Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install numpy pandas matplotlib jupyterlab ipykernel
```

### 3. Khởi chạy và thực thi notebook

Mở Jupyter Lab (hoặc mở trực tiếp file `.ipynb` bằng VS Code và chọn kernel `.venv`):

```bash
jupyter lab
```

Sau đó mở từng notebook trong thư mục `notebook/` và chọn **Run All Cells** (chạy tuần tự từ cell đầu tiên đến cell cuối).

- **Cơ chế tự động cài đặt `CovsirPhy 2.24.0`**: 3 notebook (`sir-covid-vn.ipynb`, `impact_on_params.ipynb`, `cumsum_covid.ipynb`) có sẵn cell **DEPENDENCY BOOTSTRAP** ở đầu notebook. Ở lần chạy đầu tiên, cell này sẽ tự tải mã nguồn `CovsirPhy 2.24.0` (commit `2e378de4d9e504532c9fd69a3735704f0c28b0fb`) vào thư mục `.covsirphy_2_24_exact/` và cài các thư viện phụ thuộc còn thiếu.
- **Đường dẫn dữ liệu**: Các notebook tự kiểm tra `../data` và `data`, nên có thể chạy khi thư mục làm việc hiện tại là `notebook/` hoặc thư mục gốc `SIR-covid-vn/`.

---

## Hướng dẫn chạy trên Kaggle

1. Tải notebook cần chạy lên Kaggle Notebook.
2. Với `sir-covid-vn.ipynb` và `cumsum_covid.ipynb`, tải kèm thư mục `data/` (chứa `jhu_vietnam (1).csv`, `total_vietnam (1).csv`, `cache/`) thành Kaggle Dataset và cập nhật `DATA_DIR` nếu đường dẫn nằm trong `/kaggle/input/...`.
3. Bật **Internet: ON** trong phần *Settings* của Kaggle ở lần chạy đầu tiên để cell bootstrap tải `CovsirPhy 2.24.0` và các gói phụ thuộc vào `/kaggle/working/_covsirphy_2_24_exact`.
4. Chạy **Run All**.

---

## Lưu ý & xử lý sự cố

- **Luôn chạy từ cell đầu tiên**: Không bỏ qua cell bootstrap ở đầu notebook, vì cell này thiết lập `sys.path` và các bản vá tương thích cho `pandas`/`numpy`/`covsirphy` trên Python 3.12.
- **Lỗi không tìm thấy file CSV**: Đảm bảo thư mục `data/` nằm ở gốc repo (`SIR-covid-vn/data/`) và chứa đầy đủ `jhu_vietnam (1).csv`, `total_vietnam (1).csv`.
- **Lỗi mạng ở lần chạy đầu**: Kiểm tra kết nối Internet (hoặc proxy) vì cell bootstrap cần tải `CovsirPhy 2.24.0` từ GitHub và một số gói từ PyPI. Sau khi đã tải xong vào `.covsirphy_2_24_exact/`, các lần chạy sau sẽ dùng lại bản cục bộ.
