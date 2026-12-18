# Trả lời CSS

## Quy tắc 1

- Bộ chọn: `h1, h2`
- Số phần tử khớp: 4 phần tử (1 phần tử `h1`, 3 phần tử `h2`)
- Vì sao không dùng bộ chọn rộng hơn: Bộ chọn nhóm chỉ tác động đúng các tiêu đề trong trang, không làm thay đổi phông chữ hoặc màu của phần tử nội dung khác.

## Quy tắc 2

- Bộ chọn: `.schedule > li`
- Số phần tử khớp: 4 phần tử cấp 1 của danh sách lịch
- Vì sao không dùng bộ chọn rộng hơn: Con trực tiếp của `.schedule` xác định đúng các mốc giờ cấp 1, nên không áp dụng kiểu cho danh sách giải thưởng, lưu ý hoặc các trận cấp 2.

## Quy tắc 3

- Bộ chọn: `.schedule ul li`
- Số phần tử khớp: 4 phần tử cấp 2 của danh sách lịch
- Vì sao không dùng bộ chọn rộng hơn: Bộ chọn hậu duệ giới hạn trong danh sách con nằm trong `.schedule`, nên chỉ đổi các trận đấu cấp 2 mà không làm thay đổi danh sách giải thưởng và lưu ý.
