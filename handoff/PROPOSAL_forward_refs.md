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

## Kết quả áp dụng (đã thực hiện theo khuyến nghị đã kiểm chứng)

Nguyên tắc áp dụng: chỉ chuyển/sửa câu khi **mọi từ trong câu** đều được dạy ở bài đích theo luật cộng dồn của audit (từ vựng + bảng giải thích + FAB của các bài đến bài đích). Các đề xuất không đạt điều kiện này được giữ nguyên và chuyển thành câu hỏi cho tác giả.

| # | Hành động | Kết quả audit |
|---|---|---|
| 2 | Chuyển `Idaṃ te kataṃ.` từ L14 phase 7 sang cuối L15 phase 2 | `idaṃ` hết báo |
| 7 | `puriso` → `naro` (L15 phase 2, câu 5 đổi thành "Người này tên gì?") | `puriso` hết báo (`nara` dạy ở L1) |
| 8 | Chuyển `Asmiṃ loke … sukhena vasanti.` từ L15 phase 3 sang cuối L25 phase 5 (Karaṇa) | `sukhena` hết báo |
| 1 | `Guṇavantehi bahuṃ puññaṃ kattabbaṃ` → **giữ ở L14** | Đề xuất sai: `bahuṃ` không có trong vocab/giải thích của bài 20 (chuyển đi chỉ đẩy báo động sang L20) |
| 4 | `Sabbā itthiyo …` → **giữ ở L14** | Đề xuất sai: `itthī`/`itthiyo` không có trong vocab bài nào (thiếu nội dung) |
| 6 | `Narā vajjena …` → **giữ ở L14** | Đề xuất sai: `vajja`/`vajjena` không có trong vocab bài nào (chuyển sang L23 chỉ đẩy báo động sang L23) |
| 3 | `Sākhā tena chinnā.` → giữ | Cần tác giả quyết định (thiếu nội dung) |
| 5 | `… sattesu mettaṃ karomi` → giữ | Cần tác giả quyết định: `mettā` không có trong bài nào |

Số liệu: untraced 150 → **147**; neverListed 117 → **117**. Ngưỡng CI `content_audit.yml` hạ từ 150 xuống 147 (neverListed giữ 117).

Điều cần tác giả quyết định: (a) thêm vocab `itthī`, `bahu`, `vajja`, `mettā` (`_v`) hoặc thay câu; (b) thay hoặc bỏ `Sākhā tena chinnā.`; (c) `Guṇavantehi…` nên chuyển sau khi có `bahu`, hoặc thay bằng câu khác.
