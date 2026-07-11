---
source: Đăng bản trình chiếu trên Trang Facebook _ Tài liệu dành cho nhà phát triển.html
extracted: 2026-06-26
---

The content on this page has been translated from English into another language using AI. The AI translated content may contain errors, omissions, or unintended meanings. Since AI translated language may be inaccurate or unclear, you may refer to the [original source content in English](https://developers.facebook.com/documentation/video-api/guides/slideshows#) for this page to review the intended guidance.

Was this helpful?

# Đăng bản trình chiếu trên Trang Facebook

Updated: 5 Tháng 6, 2024

Hướng dẫn này cho biết cách đăng bản trình chiếu hình ảnh trên Trang Facebook qua API Video của Meta.

## Tạo bản trình chiếu

Gửi yêu cầu `POST` đến cạnh [Video trên Trang](https://developers.facebook.com/docs/graph-api/reference/page/videos) và thêm đối tượng chứa một mảng URL hình ảnh sẽ dùng để tạo video. Hình ảnh phải được lưu trữ trên máy chủ có thể truy cập công khai. Đối tượng phải mô tả khoảng thời gian hiển thị từng hình ảnh và khoảng thời gian chuyển tiếp giữa các hình ảnh.

### Định dạng hình ảnh

JPG, JPEG, PNG, BMP, ICO

### Kích thước hình ảnh

Nếu hình ảnh có kích thước khác nhau, API này sẽ cắt và đổi thành kích thước 600x600 pixel rồi tạo video vuông. Nếu tất cả hình ảnh có kích thước giống nhau, video sẽ khớp với kích thước đó.

### Yêu cầu

* Yêu cầu phải có tối thiểu 3 hình ảnh và tối đa 7 hình ảnh.
* Mỗi hình ảnh phải có kích thước 10MB trở xuống.

### Cú pháp yêu cầu

```
POST /v25.0/{page-id}/videos
?access\_token={access-token}
&slideshow\_spec={slideshow-spec}
```

### Thông số bắt buộc

| Thông số | Mô tả |
| --- | --- |
| `access_token` | Mã truy cập Trang |
| `slideshow_spec` | Đối tượng chứa một mảng URL hình ảnh và thuộc tính mô tả video. Hãy xem phần [Thuộc tính đối tượng bản trình chiếu](https://developers.facebook.com/documentation/video-api/guides/slideshows#slideshow-object-properties) ở bên dưới. |

### Thuộc tính đối tượng bản trình chiếu

| Thuộc tính | Mô tả |
| --- | --- |
| `images_urls` *Bắt buộc* | Một mảng chứa 3-7 URL hình ảnh sẽ dùng để tạo video. |
| `duration_ms` | Số nguyên cho biết khoảng thời gian tính bằng mili giây mà mỗi hình ảnh sẽ hiển thị trong video. Giá trị mặc định là `1750`. Giá trị phải lớn hơn `0`. |
| `transition_ms` | Số nguyên cho biết khoảng thời gian tính bằng mili giây khi chuyển tiếp mờ chồng giữa các hình ảnh. Giá trị mặc định là `250`. Giá trị phải lớn hơn `0`. |

#### Yêu cầu mẫu

```
curl -X POST \
"https://graph-video.facebook.com/v25.0/1755847768034402/videos" \
-F "access\_token=EAADd..." \
-F "slideshow\_spec={ \
"images\_urls":[ \
'https://socialsizz...1.png', \
'https://socialsizz...2.png', \
'https://socialsizz...3.png' \
], \
"duration\_ms": 5000, \
"transition\_ms": 200 \
}"
```

Sau khi thành công, API này sẽ trả về ID của [Video](https://developers.facebook.com/docs/graph-api/reference/video) mới tạo.

#### Phản hồi mẫu ở định dạng JSON

```
{  "id":"277487313407856"}
```

