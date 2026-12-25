# Sổ từ vựng GMAT – hướng dẫn cho Claude

Web học từ vựng cá nhân của chủ repo. Web chạy bằng GitHub Pages: `index.html` đọc từ `words.json`.
Trả lời chủ repo bằng tiếng Việt, ngắn gọn.

## Khi được nhờ "update vào sổ tay" (thêm từ)
1. Mở `words.json`. Đây là một mảng, mỗi từ là một object:
   ```json
   {"no": 152, "id": "ten-tu", "term": "...", "pos": "n", "ipa": "/.../", "vi": "...", "ex": "...", "tip": "...", "level": "C1", "field": "...", "src": "..."}
   ```
   - `no`: số thứ tự. Từ mới lấy số lớn nhất hiện có + 1, theo đúng thứ tự người dùng đưa.
   - `id`: chữ thường, không dấu, nối bằng gạch ngang, không trùng id đã có.
   - `term`: giữ **đúng nguyên văn** từ hoặc cụm từ người dùng viết (ví dụ "is said to occur", "novel behavior"). Không rút về dạng gốc, không tách cụm.
   - `pos`: loại từ, viết tắt tiếng Anh: "n", "v", "adj", "adv", "phrasal v", "n phrase", "v phrase", "adj phrase", "phrase"; nhiều loại thì nối bằng dấu phẩy ("n, v").
   - `ipa`: phiên âm IPA.
   - `vi`: 1–2 nghĩa tiếng Việt chính.
   - `ex`: một câu ví dụ đơn giản bằng tiếng Anh.
   - `tip`: mẹo nhớ từ, tiếng Việt, một dòng thật ngắn. Phải gần gũi, dễ hiểu: liên hệ với từ tiếng Anh dễ (A1–B1), âm đọc gần giống, hoặc hình ảnh đời thường (ví dụ "plate = cái đĩa → món trên đĩa ngon = dễ chấp nhận"). **Không dùng gốc Latin/Hy Lạp** hay gốc từ mà người học không biết. Từ nào cũng phải có.
   - `level`: cấp CEFR (B2, C1, C2). Chủ yếu C1/C2, có thể có B2.
   - `field`: lĩnh vực, **viết tiếng Anh**: "General", "Academic", "Economics", "Legal", "Health (general)", "General science", "Biology / Medicine", "Science (specialised)". Dùng lại các giá trị đã có khi phù hợp.
   - `src`: nguồn, ví dụ "OG Verbal" hoặc tên bài đọc.
2. **Bỏ qua từ đã có** trong file (so `term` không phân biệt hoa thường). Báo lại những từ đã bỏ qua.
3. Chỉ thêm từ hữu ích, không quá chuyên ngành (ví dụ "circadian rhythm" thì thêm, "suprachiasmatic nuclei" thì không), trừ khi người dùng yêu cầu rõ.
4. Giữ file là JSON hợp lệ, định dạng như hiện tại, rồi commit và push lên nhánh `main` với message như "Thêm từ 152–160". Web tự cập nhật sau 1–2 phút.

## Khi được nhờ xóa từ
Xóa object của từ đó khỏi `words.json`. **Không đánh số lại** các từ còn lại, vì người dùng theo dõi việc in theo số. Commit và push lên `main`.

## Khi được nhờ "đồng bộ sổ cũ lên GitHub"
Sổ cũ trên Claude: https://claude.ai/artifact/XeKwQRfdemrF1he94DBKTh (collection `words`, mỗi document có id = `id` ở đây). Người dùng thêm/xóa từ ở đó rồi nhờ đồng bộ.
1. Đọc toàn bộ collection `words` của sổ cũ.
2. Từ có trong sổ cũ mà chưa có trong `words.json` (theo `id`): thêm vào, giữ nguyên `no`. Đổi `field` tiếng Việt sang tiếng Anh theo danh sách trên. Bỏ trường `added`.
3. Từ có trong `words.json` mà không còn trong sổ cũ: chỉ xóa nếu `no` của nó nhỏ hơn hoặc bằng `no` lớn nhất trong sổ cũ (tức là đã bị xóa ở sổ cũ). Từ có `no` lớn hơn là từ được thêm thẳng lên GitHub sau này, giữ lại.
4. Chép cả trường `status` ("known" hoặc "learned") của từng từ từ sổ cũ sang `words.json`; từ không có `status` ở sổ cũ thì bỏ trường này.
5. Không đánh số lại. Commit và push lên `main`, báo lại số từ đã thêm/xóa.

## Web
- Giao diện toàn bộ bằng tiếng Anh, chỉ nghĩa (`vi`) là tiếng Việt.
- Tab Danh sách: tìm, lọc theo lĩnh vực, bài đọc, nhóm 10 số (1–10, 11–20...), nút In.
- Tab Flashcard: mặt trước là từ + IPA, mặt sau là nghĩa + ví dụ + mẹo nhớ (Tip), có nút Trộn thẻ.
- Nút UK / US trên flashcard đọc từ bằng giọng có sẵn của trình duyệt (Web Speech API), từ mới tự có âm thanh. Link Cambridge mở trang từ điển để nghe bản thu gốc.
- Mỗi từ có nút Known (chuyển vào tab Archive) và Learned (chuyển vào tab Learned, dạng flashcard, có nút Known để chuyển tiếp vào Archive khi đã nhớ và nút Study again để học lại). Trạng thái lưu trong trường `status` của `words.json` ("known" / "learned").
- Nút **Connect GitHub**: người dùng dán token GitHub (fine-grained, chỉ quyền Contents read/write cho repo này), lưu trong localStorage của máy đó. Khi đã kết nối, Add / Delete / Known / Learned ghi thẳng vào `words.json` qua GitHub API (mỗi thao tác là một commit). Chưa kết nối thì các nút chỉ lưu trên trình duyệt.
- Vì web tự commit, **luôn `git pull` trước khi sửa `words.json`** và giữ nguyên trường `status`.
- Giữ thiết kế đơn giản, không thêm thư viện hay bước build.
