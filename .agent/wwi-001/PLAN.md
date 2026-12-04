Plan đã viết xong (chưa sửa file nào trong repo). Nội dung task chỉ có "test job mới", nên phạm vi lấy theo tiêu đề card trong `job.json`: thêm mục "Cách chạy" vào README.

## Goal

Thêm một mục `## How to run` vào `README.md`. Đây là job thử của pipeline delegation nên thay đổi giữ nhỏ. Heading viết tiếng Anh vì AGENTS.md bắt buộc mọi text trong repo là tiếng Anh. README đã có `Quick start` (setup lần đầu) và `Commands` (bảng tra lệnh). Vì vậy mục mới chỉ tả vòng chạy hằng ngày sau khi đã setup: chạy lại pipeline với data mới, sửa code không cần stack, và tắt stack.

## Files

- `README.md`

## Steps

1. Trong `README.md`, chèn `## How to run` sau đoạn cuối của `Quick start` và trước `## Overview`. Mỗi đoạn văn viết trên một dòng, lệnh đặt trong code fence `bash`. Mục gồm ba phần:
   - **Refresh the warehouse** (cần stack và `.env`): chạy lần lượt `make up`, `make extract`, `make build`, `make shape`. Thêm một câu nói rằng `make build` chạy `complete_dlt_load` trước, nên một load chưa xong sẽ dừng build.
   - **Change code without the stack**: `make check` (đúng lệnh CI chạy), `make parse`, `make build_empty`.
   - **Stop**: `make down` giữ lại data. `make clean_storage` xoá cả lake.
   - Cuối mục có một câu trỏ xuống `## Commands` để xem đủ các lệnh.
2. Trong `README.md`, kiểm tra ba điều:
   - mục mới không có số dòng, số model, số test hay kích thước;
   - mọi tên target khớp với `Makefile`;
   - hook `post_edit_check.py` không báo hard-wrap.

## Risks

- **Trùng ý với `Quick start` và `Commands`:** mục mới chỉ tả vòng chạy lặp lại và trỏ sang `Commands`, không chép lại bảng lệnh.
- **Tiêu đề card tiếng Việt, luật repo bắt buộc tiếng Anh:** heading dùng `How to run`.
- **Hook chặn hard-wrap:** mỗi đoạn, mỗi bullet viết trên một dòng.
- **Lệnh nguy hiểm:** không chạy `make extract`, `make compare`, `make maintain`, `make clean_storage` hay `docker compose down`. Chúng chỉ được nhắc tên trong tài liệu.

## Test plan

- `make check` phải xanh (không cần Docker hay `.env`).
- `git diff --stat` chỉ có `README.md`.
- Đọc lại `git diff README.md`:
  - heading ở cấp hai, nằm giữa `Quick start` và `Overview`;
  - không có prose bị hard-wrap;
  - tên target khớp `Makefile`.
- Chạy subagent `repo-reviewer` trên diff, theo CLAUDE.md của repo.

## Out of scope

- Sửa các mục khác trong `README.md`, hoặc sửa `AGENTS.md`, `docs/`, `Makefile`.
- Bản dịch tiếng Việt của README.
- Chạy stack, extract hay build thật.
- `git commit` và `git push`.

CONCERN: Task chỉ ghi "test job mới", nên phạm vi lấy từ tiêu đề card ("Thêm mục \"Cách chạy\" vào README"). Heading viết tiếng Anh (`How to run`) chứ không phải "Cách chạy", vì luật English-only của repo; nếu cần đúng chữ tiếng Việt thì sẽ vi phạm luật đó.
