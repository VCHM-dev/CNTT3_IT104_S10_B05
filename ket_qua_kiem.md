# Phiếu kết quả kiểm

Họ tên: Nguyễn Thái Hoàng
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): chrome://version-159.0.8154.113

|                                       Việc kiểm                                        |                                        Kết quả bạn thấy                                        |
| :------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------: |
|                          `python kiem_tra.py 5` (số mục đạt)                           |                                             81/81                                              |
|                 Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo)                 |                                            Web lỗi                                             |
|                  Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi)                  |                                            Web lỗi                                             |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không |                    1 thẻ sản phầm 1 dòng; 2 cột mỗi dòng; Không cuộn ngang                     |
|             390 px: bề rộng một cột chân trang (ngăn Computed, mục width)              |                                             159px                                              |
|     Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao     |         Màu trắng, vì độ ưu của .footer-col h2 là 1 class với 1 nên thắng dù ở đầu tệp         |
|      Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao      | h2 ở đầu tệp thì chữ có màu xanh, vì lúc đấy cả 2 đều lớp thẻ dẫn đến ai viết sau thì sẽ thắng |
