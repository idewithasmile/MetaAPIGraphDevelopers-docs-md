---
source: API Rights Manager _ Tài liệu dành cho nhà phát triển.html
extracted: 2026-06-26
---

The content on this page has been translated from English into another language using AI. The AI translated content may contain errors, omissions, or unintended meanings. Since AI translated language may be inaccurate or unclear, you may refer to the [original source content in English](https://developers.facebook.com/documentation/video-api/graph-api/rights-manager-api#) for this page to review the intended guidance.

Was this helpful?

# API Rights Manager

Updated: 16 Tháng 4, 2026

Với API Rights Manager, các nhà phát hành có thể xác nhận quyền sở hữu bản quyền đối với video và quản lý quy tắc khớp bản quyền bằng 2 điểm cuối mới: điểm cuối `video_copyright_rule` và điểm cuối `video_copyright`.

### Quyền

Để sử dụng API này, bạn sẽ cần [đăng ký quyền truy cập⁠](https://www.facebook.com/rights_manager/apply) vào công cụ Công cụ bảo vệ bản quyền (bạn phải đăng nhập Facebook thì mới dùng được công cụ này). Bạn có thể đọc thêm và tìm hiểu về Công cụ bảo vệ bản quyền tại [rightsmanager.fb.com⁠](https://l.facebook.com/l.php?u=https%3A%2F%2Frightsmanager.fb.com%2F&h=AUB0HqFWbW6RQlhu3bYSF6YnVPP795TJYDSauNXKlBSOVlwvU9OAfrVzBOUN1iZWVyQf41jCgsk3nV7UFas3s7TpkjE-AU-ulrJ6mQecsx56OpVLq7zL3qD0pkBHlqfD5X6-Kw).

## Giữ quyền tác giả video

Chỉ có thể áp dụng API Rights Manager cho các video trên trang. Mọi trang đều cần phải trải qua quy trình đăng ký thì mới đủ điều kiện sử dụng API này.  
Để có thể giữ quyền tác giả video, bạn cần tạo nội dung video trên Trang **Facebook**. Bạn có thể thực hiện điều này thông qua API Tải lên video hoặc API Video trực tiếp.

### Đối với video, thực hiện các bước sau:

- Tải video lên Facebook và nhận id video.
- Sử dụng API Rights Manager để giữ quyền tác giả video.

### Đối với video trực tiếp, thực hiện các bước sau:

- Tạo đối tượng live\_video và nhận id video trực tiếp.
- Sử dụng API Rights Manager để giữ quyền tác giả video trực tiếp.
- Bắt đầu phát trực tiếp bằng phần mềm phát trực tiếp của bạn.

### Chỉ để tham khảo

Nếu video sẽ **chỉ** được dùng làm video tham chiếu và **không** được dùng để tiêu thụ và phân phối trên Facebook, bạn cần tải video lên bằng thông số ["reference\_only"](https://developers.facebook.com/docs/graph-api/reference/video) và gọi API Công cụ bảo vệ bản quyền bằng thông số [`is_reference_video`](https://developers.facebook.com/docs/graph-api/reference/video-copyright#Creating). Khi phát trực tiếp, bạn chỉ cần đảm bảo gọi Rights Manager có "is\_reference\_video" trước khi phát trực tiếp. Video hoặc video trực tiếp sẽ không xuất hiện trong Thư viện video của bạn và sẽ chỉ hiển thị với Quản trị viên, trong phần File tham chiếu của công cụ Rights Manager.

## Tìm hiểu các điểm cuối `video_copyright_rule` và `video_copyright`

* Điểm cuối `video_copyright_rule`: Điểm cuối này cho phép bạn tạo quy tắc bản quyền. Ví dụ: bạn có thể xác định điều kiện kích hoạt báo cáo bản quyền và loại hành động cần thực hiện.
* Điểm cuối `video_copyright`: Bạn có thể sử dụng điểm cuối này để giữ quyền tác giả một video cụ thể. Bạn cũng có thể chỉ định quyền sở hữu bản quyền và áp dụng quy tắc bản quyền tại đây.

## Điểm cuối `video_copyright_rule`

Với điểm cuối [`video_copyright_rule`](https://developers.facebook.com/docs/graph-api/reference/video-copyright-rule), bạn có thể tạo quy tắc bản quyền để xác định hành động cần thực hiện đối với video khớp với những quy tắc này. Ví dụ: với tư cách người nắm giữ bản quyền, bạn có thể tạo quy tắc bản quyền để cho phép sử dụng video không quá 3 phút.

Có một số loại điều kiện:

* `GEO`: Xác định liệu có xem được video ở một vị trí nhất định không. Ví dụ: nếu có thể xem video ở Vương quốc Anh và điều kiện địa lý là "Vương quốc Anh và Hoa Kỳ", thì video đáp ứng điều kiện.
* `OVERLAP_DURATION`: Xác định thời lượng khớp (ví dụ: trên hoặc dưới 2 hoặc 3 phút)
* `MATCH_OVERLAP_PERCENTAGE`: Xác định phần trăm khớp của video trùng khớp (ví dụ: lớn hơn hoặc nhỏ hơn 20% của video trùng khớp)
* `REFERENCE_OVERLAP_PERCENTAGE`: Xác định phần trăm khớp của file tham chiếu (ví dụ: trên hoặc dưới 50%)
* `MONITORING_TYPE`: Xác định xem video, âm thanh khớp hay cả video và âm thanh đều khớp
* `PUBLISHER_TYPE`: Video đã khớp thuộc sở hữu của Trang, Trang cá nhân hay cả hai.
* `PRIVACY`: Xác định xem video trùng khớp là công khai, không công khai hay cả hai. Video không công khai có đối tượng giới hạn. Ví dụ: video hiển thị với bạn bè của một người hoặc một nhóm là video không công khai.

Có bốn loại hành động khả dụng:

* `TRACK`: Hành động này cho phép bạn theo dõi video trùng khớp mà không cần thực hiện bất kỳ hành động nào. Trong tương lai, bạn cũng có thể xem thông tin chi tiết về video trùng khớp.
* `MONETIZE`: Hành động này cho phép bạn tăng doanh thu quảng cáo từ video. Hành động này yêu cầu bạn thiết lập Thanh toán. Bạn có thể thực hiện thao tác này từ phần Rights Manager của Cài đặt Trang.
* `BLOCK`: Chặn video nghĩa là video sẽ không hiển thị ở bất kỳ vị trí địa lý nào mà bạn sở hữu video
* `MANUAL_REVIEW`: Hành động này sẽ gửi video trùng khớp đến phần Xét duyệt thủ công của Rights Manager để bạn có thể áp dụng hành động theo cách thủ công đối với video trùng khớp. Video trùng khớp trong phần xét duyệt thủ công của bạn sẽ hết hạn sau 30 ngày.

## Tạo quy tắc bản quyền

Bạn có thể tạo quy tắc bản quyền bằng cách gửi yêu cầu POST đến cạnh `video_copyright_rules` tại đường dẫn sau: [`POST/{pageid}/video_copyright_rules`](https://developers.facebook.com/docs/graph-api/reference/video-copyright-rule#Creating).

```
curl \
-X POST \
'https://graph.facebook.com/v2.6/405152342992687/video\_copyright\_rules' \
-F 'access\_token=XXXXXXXX' \
-F 'name="testrule"' \
-F 'condition\_groups=[{action:"MANUAL\_REVIEW",conditions:[{type:"MONITORING\_TYPE",operator:"IS",value:"VIDEO\_ONLY"},{type:"OVERLAP\_DURATION",operator:"LESS\_THAN",value:120000},{type:"GEO",operator:"IN\_SET",value:["AR","AU"]}]}]'
```

## Đọc quy tắc bản quyền

Hãy gửi [`GET /video_copyright_rule_id request`](https://developers.facebook.com/documentation/video-api/graph-api/d) để biết thêm thông tin về quy tắc bản quyền.

Lưu ý rằng trong ví dụ này, `576407315867188` là ID quy tắc bản quyền.

```
curl \
-X GET \
'https://graph.facebook.com/v2.6/576407315867188?&access\_token=XXXXXXXX' \
```

## Xóa quy tắc bản quyền

Bạn có thể xóa video trực tiếp bằng cách gửi yêu cầu [`DELETE /video_copyright_rule_id`](https://developers.facebook.com/docs/graph-api/reference/video-copyright-rule#Deleting).

## Điểm cuối `video_copyright`

Điểm cuối `video_copyright` cho phép bạn chỉ định video mà bạn muốn giữ quyền tác giả. Từ điểm cuối này, bạn có thể đưa các trang hoặc người dùng khác vào danh sách hợp lệ để sử dụng video tham khảo. Ví dụ: nếu bạn có 3 trang và muốn giữ quyền tác giả một video nhất định để có thể phát trên tất cả các trang, thì bạn có thể chỉ định những trang đó trong danh sách hợp lệ.

## Tạo điểm cuối `video_copyright`

Bạn có thể gửi yêu cầu `POST` đến cạnh [`video_copyrights`](https://developers.facebook.com/docs/graph-api/reference/video-copyright#Creating) từ các đường dẫn sau: `/{page_id}/video_copyrights`

Lưu ý rằng trong ví dụ này, `576425449198708` là ID video biểu thị video sẽ có bản quyền.

```
curl \
-X POST \
'https://graph.facebook.com/v2.6/405152342992687/video\_copyrights' \
-F 'access\_token=XXXXXXXX' \
-F 'copyright\_content\_id=576425449198708' \
-F 'is\_reference\_video=true' \
-F 'monitoring\_type=VIDEO\_ONLY' \
-F 'rule\_id=576407315867188' \
-F 'whitelisted\_ids=[139577256378818]' \
-F 'ownership\_countries=[“us”,”ca”]' \
Return values: Video copyright id.
{"id":"576425925865327"}
```

Đối với video bất kỳ, bạn có thể truy vấn trường "copyright" để biết thêm thông tin về nút `video_copyright`.

```
curl \
-X GET \
'https://graph.facebook.com/v2.6/576407315867188?fields=copyright&access\_token=XXXXXXXX' \
```

Các chức năng Cập nhật, Đọc và Xóa cũng khả dụng cho điểm cuối `video_copyright`. Để biết thêm thông tin, vui lòng tham khảo [tài liệu về điểm cuối bản quyền video](https://developers.facebook.com/docs/graph-api/reference/video-copyright).
