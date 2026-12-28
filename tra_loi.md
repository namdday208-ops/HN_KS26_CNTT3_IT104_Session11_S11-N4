# Tra loi N4

## Bề rộng thẻ

- 390 px: 358 px
- 768 px: 360 px
- 1024 px: 236 px
- 1280 px: 300 px

## Thử `flex-basis: 50%`

Nếu đặt `flex-basis: 50%` trong khối 768 px, mỗi dòng chỉ có một thẻ. Vì `50%` của vùng nội dung là 368 px, trong khi có `gap: 1rem` (16 px) nên hai thẻ cần 368 px + 368 px + 16 px = 752 px, lớn hơn bề ngang nội dung 736 px. Do đó thẻ thứ hai xuống dòng.
