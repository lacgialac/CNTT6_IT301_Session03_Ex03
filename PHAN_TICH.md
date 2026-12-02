# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

Mã cũ ghép theo kiểu `code[0] + reverse_code(code[1:])`.

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| reverse_code("ABC") | reverse_code("BC") | "A" + "BC" = "ABC" |
| reverse_code("BC") | reverse_code("C") | "B" + "C" = "BC" |
| reverse_code("C") | reverse_code("") | "C" + "" = "C" |
| reverse_code("") | không gọi tiếp | "" |

Kết quả không đổi vì ký tự đầu được đặt lại ngay ở đầu chuỗi, tức đúng chỗ cũ của nó, nên mỗi lần quay lên chỉ dựng lại chuỗi ban đầu.

Cách sửa phần ghép: đặt ký tự đầu vào cuối, `return reverse_code(code[1:]) + code[0]`. Chạy lại thì lần lượt ra "", "C", "CB", "CBA".

## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú |
|---|---|---|
| 1 | "7887" | độ dài 4, khác 1; ký tự đầu và cuối đều là 7 nên gọi tiếp với code[1:-1] |
| 2 | "88" | độ dài 2, khác 1; 8 bằng 8 nên gọi tiếp với code[1:-1] |
| 3 | "" | độ dài 0, khác 1 nên không dừng; chạy tới code[0] và báo IndexError |

Lời gọi thứ 3 gây IndexError vì chuỗi rỗng không có ký tự nào để lấy code[0]. Cơ sở cũ chỉ bắt len(code) == 1, còn chuỗi độ dài chẵn rút về chuỗi rỗng chứ không bao giờ về 1 ký tự.

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

"121" có độ dài lẻ nên chạy "121" rồi "2". Chuỗi "2" có độ dài 1, bị cơ sở len(code) == 1 bắt và trả True, không bao giờ chạm tới chuỗi rỗng.

Thử mã độ dài lẻ không đối xứng "12341": ký tự đầu và cuối đều là 1 nên xét tiếp "234", ở đây 2 khác 4 nên trả False. Kết quả đúng và không lỗi, nên mã cũ chỉ sai với độ dài chẵn.

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

Cơ sở mới: `if len(code) <= 1: return True`. Điều kiện này bắt cả chuỗi rỗng (đích của độ dài chẵn) lẫn chuỗi một ký tự (đích của độ dài lẻ). Khi so ký tự đầu với ký tự cuối tôi dùng thêm `.lower()` để không phân biệt chữ hoa, chữ thường.

- "" : độ dài 0 nên trả True ngay.
- "11" : 1 bằng 1, xét tiếp "" và trả True.
- "12" : 1 khác 2 nên trả False.

Cả ba đều ra đúng, không còn IndexError.

## 5. Ba câu hỏi kiểm tra sau khi sửa

reverse_code:
1. Cơ sở: chuỗi rỗng trả về chuỗi rỗng, đúng.
2. Phần ghép: đảo phần còn lại rồi đặt code[0] vào cuối, đúng, ví dụ "ABC" ra "CBA".
3. Tiến về cơ sở: mỗi lần gọi với code[1:] ngắn đi 1 ký tự nên cuối cùng tới chuỗi rỗng.

is_symmetric:
1. Cơ sở: độ dài 0 hoặc 1 trả True, đúng với đề bài.
2. Phần ghép: nếu ký tự đầu khác ký tự cuối thì trả False; nếu bằng nhau thì kết quả đúng bằng kết quả của phần giữa code[1:-1].
3. Tiến về cơ sở: mỗi lần gọi chuỗi ngắn đi 2 ký tự, độ dài lẻ rút về 1, độ dài chẵn rút về 0, cả hai đều là cơ sở.

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự

reverse_code với mã dài k ký tự gọi đệ quy k lần, tổng cộng k + 1 lời gọi tính cả lời gọi đầu và lời gọi với chuỗi rỗng.

is_symmetric với mã dài k ký tự gọi đệ quy khoảng k // 2 lần, tổng cộng khoảng k // 2 + 1 lời gọi.

Với mã dài 5.000 ký tự, reverse_code cần 5.001 lời gọi lồng nhau và is_symmetric cần khoảng 2.501. Cả hai đều vượt giới hạn đệ quy mặc định của Python (khoảng 1.000) nên sẽ báo RecursionError, vì mỗi lời gọi chưa xong vẫn nằm trên ngăn xếp. Mã giao dịch thật chỉ dài 1 đến 20 ký tự nên chỉ cần tối đa 21 và 11 lời gọi, không gặp vấn đề này.

## 7. Bốn bộ dữ liệu thử cho is_symmetric

| Loại mã | Mã thử | Kết quả mong đợi | Mã cũ | Sau khi sửa |
|---|---|---|---|---|
| Đối xứng, độ dài lẻ | "12321" | True | True | True |
| Đối xứng, độ dài chẵn | "1221" | True | IndexError | True |
| Không đối xứng, chỉ khác ở giữa | "123421" | False | False | False |
| Mã rỗng | "" | True | IndexError | True |
