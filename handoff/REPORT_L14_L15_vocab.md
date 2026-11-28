# Báo cáo rà soát từ vựng bài 14 & 15 (IN4-66)

Branch: `arena/86a07502-palineti` (gốc `78b476e`).

## 1. Kết quả đo

| Chỉ số | Trước | Sau | Ghi chú |
|---|---|---|---|
| untraced (toàn khoá) | 203 | **150** | 53 từ giảm nhờ sửa bộ đo, không sửa dữ liệu bài |
| neverListed (toàn khoá) | 162 | **117** | như trên |
| bài 14 untraced | 30 | 18 | |
| bài 15 untraced | 22 | 6 | |

- Không sửa `lib/data/lessons/*`, không thêm mục `kLessonNNVocab` nào. Lý do: mọi từ còn lại
  hoặc không có nguồn trong bảng giảng/FAB của chính bài đó (quy tắc 1 trong hướng dẫn),
  hoặc là dạng ngữ pháp/biến thể của gốc đã học nên không cần thêm từ vựng.
- Ngưỡng CI (`.github/workflows/content_audit.yml`) hạ từ 203/162 xuống **150/117** (ratchet).
- `generate_locale_sidecars.py`: PASS.

## 2. Thay đổi bộ đo (`tools/audit_vocab_coverage.py`)

Mỗi thay đổi có lý do ghi trong code:

1. **Dạng trong wordEn** (`kattabba / kātabba`, `pacanta / pacamāna`): mọi dạng liệt kê sau dấu `/` được coi là từ đã dạy.
2. **Tương lai `tl: X`** trong gloss (`Gacchati … tl: gamissati`): `X` là gốc đã dạy.
3. **Chú thích tiền tố** `(ā+vi+yama)` bị bỏ khi tách dạng. Chú thích khác trong ngoặc như `(kara)` vẫn giữ.
4. **Bất quy tắc** (`IRREGULAR_FORMS`): `hontu`→`hotu`; `pātabba`→`pivati`; `nahātabba`→`nahāyati`.
5. **Phân từ**: `-anta` → thân `-at-` (arahato, bhagavatā) và thân rút `-nt-` (aviheṭhayaṃ ~ pacaṃ).
6. **Gerundive `-tabba`, quá khứ phân từ `-ita`, aorist 1sg/3pl `-iṃ/-iṃsu`** từ gốc đã dạy.
   Cố ý **không** thêm thân aorist `-i` trần: nó khớp mọi nguyên âm (bhuñjo, passo) như dương tính giả.
7. **Đuôi** `eyyāsi` (khả năng cách 2sg, bài 12).
8. **Hư từ** có lý do: `tatth` (lược âm của tattha), `tathā`/`yathā` (cặp tương quan như tatra/yatra), `nanu` (tiểu từ hỏi), `tesānaṃ` (dạng dài của tesaṃ).
9. **Từ tiếng Anh**: `answer`, `adjective` (hướng dẫn quiz).
10. **Tên hậu tố** trong đáp án trắc nghiệm: `-tara`, `-īya` (bài 15 q05).

Đã rà từng từ được truy vết mới (khoảng 25 từ, toàn khoá). Đa số khớp đúng về ngữ pháp. Đã sửa ba khớp sai: `aparāyaṃ`→`yama` (do chú thích ngoặc), `desaṃ` và `care` (do quy tắc aorist `-i` quá rộng, đã bỏ).
Còn một khớp lỏng: `aparāyaṃ`→`parā` (tiền tố). Từ này vẫn được tính là truy vết, và gốc đúng `apara` đã dạy ở bài 13, nên kết quả đếm không sai, nhưng cơ chế khớp chưa chính xác.

## 3. Phân loại 54 từ

Quy ước: **đã-truy-vết** = bộ đo đã nhận sau thay đổi mục 2; **chờ-tác-giả** = cần quyết định nội dung/thứ tự.
Ghi chú: hướng dẫn ghi 55 từ; hai danh sách thực tế có 54. `asukasmiṃ` trong hướng dẫn không còn xuất hiện trong dữ liệu hiện tại nên không có trong bảng.

### Bài 14

| từ | phân loại | căn cứ | hành động |
|---|---|---|---|
| answer | báo-động-giả-Anh | Tiếng Anh trong hướng dẫn quiz | đã-truy-vết (ENGLISH_STOP) |
| aparesaṃ | biến-cách-chưa-dạy | gốc `apara` đã dạy bài 13; đuôi `-esaṃ` chỉ dạy bài 15 | chờ-tác-giả |
| aviheṭhayaṃ | dạng-ngữ-pháp | `aviheṭhayanta` (vocab bài 14); dạng rút `-nt-` như `pacaṃ` trong bảng bài 14 | đã-truy-vết |
| bahuṃ | thiếu-thật + vi-phạm-thứ-tự | `bahu` không có trong bài 14; dạy lần đầu bài 20 | chờ-tác-giả |
| bujjhitabbāni | dạng-ngữ-pháp | `bujjhati` (bài 11/12) + `-tabba` (bài 14 phase 4) | đã-truy-vết |
| bujjhitāni | dạng-ngữ-pháp | `bujjhati` + `-ita` (bài 14 phase 3) | đã-truy-vết |
| care | dạng-ngữ-pháp (khoảng trống bộ đo) | `carati` (vocab bài 14); khả năng cách 3sg `-e` (bài 12) | chờ-tác-giả hoặc bổ sung đuôi `-e` (chưa làm: quá lỏng) |
| daṭṭhabbaṃ | gốc-bất-quy-tắc-chưa-dạy | gerundive của `dis/passa` (daṭṭhuṃ); bảng bài 14 ghi `passitabba` | chờ-tác-giả |
| desaṃ | thiếu-thật | `desa` (nơi, quốc độ) không có trong vocab/teaching bài 1–14 | chờ-tác-giả |
| guṇavantehi | vi-phạm-thứ-tự | `guṇavantu` chỉ dạy bài 15 | chờ-tác-giả (đổi bài tập hoặc chuyển từ) |
| idaṃ | vi-phạm-thứ-tự | đại từ `idaṃ` dạy bài 15 | chờ-tác-giả |
| itthiyo | vi-phạm-thứ-tự | `itthī` vocab bài 16 | chờ-tác-giả |
| karomi | đã-học | `karoti` (bài 6); thân `kara` trong ngoặc của mục vocab | đã-truy-vết |
| khittaṃ | gốc-chưa-dạy | `khipati` không có trong vocab bài 1–14 (`khipāhi` bài 15); phân từ bất quy tắc | chờ-tác-giả |
| kātabbaṃ | đã-học (biến thể chính tả) | vocab "kattabba / kātabba" | đã-truy-vết |
| likhitāni | dạng-ngữ-pháp | `likhati` (bài 5) + `-ita` | đã-truy-vết |
| mettaṃ | thiếu-thật | `mettā` không có trong bài 1–14 (xuất hiện bài 20, 22) | chờ-tác-giả |
| nahātabbaṃ | dạng-ngữ-pháp | `nahāyati` (bài 6) + `-tabba`, gốc rút `nahā-` | đã-truy-vết (IRREGULAR_FORMS) |
| nisīdiṃ | dạng-ngữ-pháp | `nisīdati` (bài 5) + aorist 1sg (bài 7) | đã-truy-vết |
| pacchā | thiếu-thật | không có trong bài 1–14 | chờ-tác-giả |
| passiṃ | dạng-ngữ-pháp | `passati` (bài 4) + aorist 1sg | đã-truy-vết |
| pure | thiếu-thật | không có trong bài 1–14 | chờ-tác-giả |
| pūjitā | dạng-ngữ-pháp | `pūjeti` (bài 5) + `-ita` | đã-truy-vết |
| sattesu | thiếu-thật | `satta` (chúng sinh) chưa có mục vocab; `sattā` xuất hiện bài 16/20 | chờ-tác-giả |
| sayanto | gốc-chưa-dạy | `sayati` không có trong vocab/teaching | chờ-tác-giả |
| sākhā | thiếu-thật | không có trong bất kỳ bài nào | chờ-tác-giả |
| tatth | hư-từ | lược âm của `tattha` | đã-truy-vết (FUNCTION_WORDS) |
| upasaṃkami | dạng-ngữ-pháp (khoảng trống bộ đo) | `upasaṅkamati` (vocab bài 14) + aorist 3sg `-i` | chờ-tác-giả hoặc bổ sung đuôi (chưa làm) |
| vajjena | vi-phạm-thứ-tự + thiếu | `vajja` dạy bài 23 | chờ-tác-giả |
| vippamuttassa | gốc-chưa-dạy | `vippamuccati` không có trong bài 1–15 | chờ-tác-giả |

### Bài 15

| từ | phân loại | căn cứ | hành động |
|---|---|---|---|
| adjective | báo-động-giả-Anh | Tiếng Anh trong hướng dẫn quiz | đã-truy-vết (ENGLISH_STOP) |
| arahato | dạng-ngữ-pháp | `arahanta` (vocab bài 15), biến cách như `pacanta` | đã-truy-vết |
| asukena / asuko / asukāya | thiếu-thật (placeholder "X") | "asuka" không có trong teaching/FAB bài 15 | chờ-tác-giả |
| bhagavatā | biến-cách-đã-dạy | `bhagavantu` (bài 11, 15); `-vantu` biến như `pacanta` | đã-truy-vết |
| bhajitabbā | dạng-ngữ-pháp | `bhajati` (bài 12) + `-tabba` | đã-truy-vết |
| dhoveyyāsi | dạng-ngữ-pháp | `dhovati` (bài 1/5) + khả năng cách 2sg (bài 12) | đã-truy-vết (đuôi `eyyāsi`) |
| gacchāhi | dạng-ngữ-pháp | `gacchati` + mệnh lệnh cách `-āhi` (bài 11) | đã-truy-vết |
| gamissanti / gamissāma | dạng-ngữ-pháp | tương lai `gamissati` (bài 9, gloss "tl:") | đã-truy-vết |
| gaṇhāhi | dạng-ngữ-pháp | `gaṇhāti` (bài 3) + mệnh lệnh | đã-truy-vết |
| hontu | biến-thể-chính-tả | `hotu` (vocab bài 15) | đã-truy-vết (IRREGULAR_FORMS) |
| jāti | thiếu-thật | không có trong bài 1–15 | chờ-tác-giả |
| nanu | hư-từ | tiểu từ hỏi | đã-truy-vết (FUNCTION_WORDS) |
| puriso | vi-phạm-thứ-tự | `purisa` dạy bài 20 | chờ-tác-giả |
| pātabbaṃ | dạng-ngữ-pháp | `pivati` (bài 6) + `-tabba`, gốc `pā-` | đã-truy-vết (IRREGULAR_FORMS) |
| saṅgaṇhitabbā | dạng-ngữ-pháp | `saṅgaṇhāti` (bài 3/6) + `-tabba` | đã-truy-vết |
| sukhena | vi-phạm-thứ-tự + thiếu | `sukha` vocab bài 25; bài 15 chỉ có `sukhita` | chờ-tác-giả |
| tara | báo-động-giả | lựa chọn `-tara` trong câu hỏi trắc nghiệm (q05) | đã-truy-vết (SUFFIX_MENTIONS) |
| tathā / yathā | hư-từ tương quan | cặp `yathā … tathā`, như `tatra/yatra` | đã-truy-vết (FUNCTION_WORDS) |
| tesānaṃ | hư-từ | dạng dài của `tesaṃ` | đã-truy-vết (FUNCTION_WORDS) |
| īya | báo-động-giả | lựa chọn `-īya` trong câu hỏi trắc nghiệm | đã-truy-vết (SUFFIX_MENTIONS) |

## 4. Vi phạm thứ tự (cần quyết định của tác giả)

Đây là vi phạm trực tiếp yêu cầu "bài tập không hỏi dịch từ chưa dạy":
- Bài 14: `guṇavantehi` (bài 15), `idaṃ` (bài 15), `itthiyo` (bài 16), `vajjena` (bài 23), `bahuṃ` (bài 20).
- Bài 15: `puriso` (bài 20), `sukhena` (bài 25).

Phương án cho tác giả: (a) chuyển câu bài tập sang bài dạy sau; (b) thay từ bằng từ đã dạy; (c) dạy từ sớm hơn (cần nội dung bảng giảng mới). Không tự sửa vì không có nguồn trong bài.

## 5. Từ thiếu nội dung (cần tác giả soạn)

`bahuṃ`, `desaṃ`, `mettaṃ`, `pacchā`, `pure`, `sattesu`, `sākhā`, `jāti`, `asuka` (placeholder). Không thêm mục vocab vì quy tắc "không tự soạn nội dung mới".

## 6. Khoảng trống của bộ đo (root_of) để cải tiến tiếp

Các dạng sau vẫn chưa nhận diện được, có thể nhận diện khi có quyết định về đuôi:
- `care`: khả năng cách 3sg `-e` (cần đuôi đơn, có nguy cơ khớp quá rộng).
- `upasaṃkami`: aorist 3sg `-i` (cùng lý do).
- `aparesaṃ`: đuôi `-esaṃ` (chỉ dạy ở bài 15).
- `khittaṃ`, `daṭṭhabbaṃ`, `vippamuttassa`: phân từ bất quy tắc. Nên đưa vào `IRREGULAR_FORMS` khi có gốc đã dạy.

## 7. Kiểm tra

```
python3 tools/_extract_corpus.py
python3 tools/audit_vocab_coverage.py --max-untraced 150 --max-neverlisted 117   # exit 0
python3 tools/generate_locale_sidecars.py                                        # PASS
```

Không có Flutter/Dart SDK trong môi trường; không chạm file `.dart`, nên không cần kiểm tra cú pháp Dart.
