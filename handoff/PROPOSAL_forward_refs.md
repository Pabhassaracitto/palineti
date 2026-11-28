# Đề xuất xử lý vi phạm thứ tự (bài tập dùng từ được dạy sau) — IN4-66

Trạng thái: **chỉ đề xuất**. Chưa sửa `lib/data/lessons/*`. Cần tác giả duyệt từng dòng
trước khi áp dụng (ràng buộc: không đổi nội dung bài ngoài các sửa đã được phê duyệt).

Vị trí dưới đây lấy từ `tools/corpus.json` (phase id và segment).

## Bài 14 — `lesson14_phase7` (mind_game)

| # | Câu hiện tại | Từ dạy sau | Dạy ở | Phương án đề xuất |
|---|---|---|---|---|
| 1 | `Guṇavantehi bahuṃ puññaṃ kattabbaṃ.` | `guṇavantehi` (L15), `bahuṃ` (L20) | L15, L20 | **Chuyển** câu sang sau bài 20. Không có từ thay thế đã dạy trọn vẹn. |
| 2 | `Idaṃ te kataṃ.` | `idaṃ` (L15) | L15 | **Chuyển** sang bài 15 (sau khi dạy đại từ `ima`). Ngắn, không cần sửa nghĩa. |
| 3 | `Sākhā tena chinnā.` | `sākhā` (không có trong bài nào) | — | **Thay** bằng câu dùng từ đã dạy, hoặc **bỏ** nếu tác giả không cần câu này. Cần tác giả quyết định (thiếu nội dung). |
| 4 | `Sabbā itthiyo dhammaṃ sunantiyo … nisīdiṃsu.` | `itthiyo` (L16) | L16 | **Chuyển** sang bài 16 trở lên. |
| 5 | `… sabbesu sattesu mettaṃ karomi.` | `sattesu` (L16), `mettaṃ` (không có trong bài nào) | L16; — | **Thiếu nội dung** (mettā chưa được dạy). Tác giả quyết định: dạy `mettā` hoặc bỏ câu. |
| 6 | `Narā vajjena dinnaṃ osadhaṃ … passiṃsu.` | `vajjena` (L23) | L23 | **Chuyển** sang bài 23 trở lên, hoặc bỏ. |

## Bài 15 — `lesson15_phase2` và `lesson15_phase3` (mind_game)

| # | Câu hiện tại | Từ dạy sau | Dạy ở | Phương án đề xuất |
|---|---|---|---|---|
| 7 | `Ko nāma ayaṃ puriso?` (phase2) | `puriso` (L20 `purisa`) | L20 | **Thay** `puriso` → `naro` (nominative của `nara`, đã dạy ở bài 1: "người đàn ông, người"). Đây là thay đổi một từ, giữ nguyên cấu trúc câu. |
| 8 | `Asmiṃ loke ca paramhi ca guṇavantā sukhena vasanti.` (phase3) | `sukhena` (L25 `sukha`) | L25 | **Chuyển** sang bài 25 trở lên, hoặc thay `sukhena` bằng từ đã dạy nếu tác giả chấp nhận đổi nghĩa nhẹ. |

## Lưu ý về bộ đo

- Bộ đo báo `sākhā` là "dạy sau" vì `root_of()` khớp nhầm `sākhā → khī` (quy tắc tiền tố quá lỏng).
  Đúng ra `sākhā` là **chưa có trong danh sách từ**. Đã ghi trong `handoff/REPORT_L14_L15_vocab.md`.
  Sửa lỗi này nằm ngoài phạm vi IN4-66 (thay đổi `root_of` ảnh hưởng toàn khoá); để riêng.
- Sau khi tác giả áp dụng các phương án, chạy lại:
  `python3 tools/_extract_corpus.py && python3 tools/audit_vocab_coverage.py --max-untraced <mới> --max-neverlisted <mới>`
  và hạ ngưỡng CI tương ứng (ratchet). Lưu ý: chuyển/bỏ câu sẽ đổi số khóa sidecar, nên phải chạy
  `python3 tools/generate_locale_sidecars.py` và dịch lại phần thay đổi.
