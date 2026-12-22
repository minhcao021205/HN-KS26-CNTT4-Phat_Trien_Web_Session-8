# Trả lời bài N4

1. Khi chuột phải vào dòng chữ “Nha khoa Răng Xinh” ở đầu trang và chọn **Kiểm tra**, phần tử được chọn là thẻ `<p class="site-name">`. Vì dòng chữ này nằm bên trong thẻ `p` có class `site-name`, nên DevTools chọn chính phần tử chứa văn bản đó.

2. Nếu bỏ `position` khỏi `.dialog`, liên kết `.close-link` có `position: absolute` sẽ không còn lấy `.dialog` làm điểm tựa. Phần tử tổ tiên gần nhất có `position` khác `static` là `.overlay` (đang có `position: fixed`), vì vậy liên kết sẽ định vị theo `.overlay` thay vì theo hộp thông báo.
