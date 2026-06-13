<div align="center">

# ♟️ Chess AI Arcade

### Game cờ vua Python với nhiều chế độ AI

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Arcade](https://img.shields.io/badge/Python_Arcade-7C3AED?style=for-the-badge)
![AI](https://img.shields.io/badge/Game_AI-111827?style=for-the-badge)
![Minimax](https://img.shields.io/badge/Minimax_AlphaBeta-F59E0B?style=for-the-badge)

</div>

---

## 🎮 Giới thiệu

**Chess AI Arcade** là trò chơi cờ vua xây dựng bằng Python và thư viện Arcade. Dự án tập trung vào việc triển khai logic cờ vua, giao diện game 2D và nhiều chiến thuật AI khác nhau.

---

## 🤖 Các chế độ AI

| AI | Cách hoạt động | Độ khó |
|---|---|---|
| 🎲 Random AI | Chọn nước đi hợp lệ ngẫu nhiên | Dễ |
| 🧠 Minimax AI | Duyệt cây nước đi bằng Minimax + Alpha-Beta pruning | Khó hơn |
| ⚖️ Hybrid AI | Lấy top nước đi tốt rồi chọn ngẫu nhiên để khó đoán | Trung bình/cao |

---

## 🧩 Cách AI ra quyết định

```text
Lấy danh sách nước đi hợp lệ
        ↓
Đánh giá trạng thái bàn cờ
        ↓
Tìm nước đi tốt nhất theo chiến thuật AI
        ↓
Cập nhật bàn cờ và lượt chơi
```

---

## 🗂️ Cấu trúc project

```text
chess-AI/
├── main.py      # Giao diện game và điều khiển chính
├── engine.py    # Logic bàn cờ, AI, đánh giá nước đi
├── moves.py     # Xử lý nước đi
├── assets/      # Hình ảnh quân cờ/tài nguyên game
└── README.md
```

---

## 🚀 Chạy game

### 1. Cài thư viện

```bash
pip install arcade
```

### 2. Chạy game

```bash
python main.py
```

---

## ⚙️ Tùy chỉnh AI

Trong `main.py`, bạn có thể thay đổi chế độ AI:

```python
AI_TYPE = "random"   # random | minimax | hybrid
```

Có thể điều chỉnh thêm:

- `depth`: độ sâu tìm kiếm của Minimax
- `top_n`: số nước đi tốt nhất dùng cho Hybrid AI

---

## 🧭 Roadmap

- [ ] Thêm menu chọn độ khó
- [ ] Thêm highlight nước đi hợp lệ
- [ ] Thêm âm thanh khi di chuyển/ăn quân
- [ ] Tối ưu tốc độ Minimax
- [ ] Thêm màn hình kết thúc ván
- [ ] Thêm ảnh demo vào README

---

<div align="center">

Một project kết hợp giữa game, thuật toán và AI cơ bản.  
Author: [Nhữ Trung Hải](https://github.com/nhutrunghai)

</div>
