---
source: Đăng _ Tài liệu dành cho nhà phát triển.html
extracted: 2026-06-26
---

The content on this page has been translated from English into another language using AI. The AI translated content may contain errors, omissions, or unintended meanings. Since AI translated language may be inaccurate or unclear, you may refer to the [original source content in English](https://developers.facebook.com/documentation/video-api/guides/publishing#) for this page to review the intended guidance.

Was this helpful?

# Đăng

Updated: 21 Tháng 6, 2024

Với API Video, bạn có thể đăng [Video](https://developers.facebook.com/docs/graph-api/reference/video) và [Thước phim](https://developers.facebook.com/documentation/video-api/guides/reels-publishing) trên [Trang Facebook](https://developers.facebook.com/docs/graph-api/reference/page).

## Yêu cầu

Để đăng video trên một Trang, bạn sẽ cần có:

* Mã truy cập Trang do một người có thể thực hiện tác vụ `CREATE_CONTENT` trên Trang đó yêu cầu
* Người yêu cầu mã này phải cho phép ứng dụng của bạn sử dụng các quyền sau đây qua phương thức Đăng nhập bằng Facebook:
  + [`pages_show_list`](https://developers.facebook.com/docs/permissions/reference/pages_show_list)
  + [`pages_read_engagement`](https://developers.facebook.com/docs/permissions/reference/pages_read_engagement)
  + [`pages_manage_posts`](https://developers.facebook.com/docs/permissions/reference/pages_manage_posts)
* Mã tham chiếu video
  + Bạn nhận được mã tham chiếu này khi tải file video lên máy chủ Meta bằng [API Tải lên nối tiếp](https://developers.facebook.com/documentation/video-api/guides/publishing#upload-a-video-file)

## Đăng video

Để đăng video, hãy gửi yêu cầu `POST` đến điểm cuối `/<PAGE_ID>/videos` kèm theo

```
curl -X POST \
"https://graph-video.facebook.com/v25.0/<PAGE\_ID>/videos" \
-F "access\_token=<PAGE\_ACCESS\_TOKEN>" \
-F "title=<VIDEO\_TITLE>" \
-F "description=<VIDEO\_DESCRIPTION>" \
-F "fbuploader\_video\_file\_chunk=<UPLOADED\_FILE\_HANDLE>"
```

Khi thành công, ứng dụng của bạn sẽ nhận được phản hồi JSON chứa ID video.

```
{
"id":"<VIDEO\_ID>"
}
```

## Tải file video lên

Nội dung dưới đây được lấy từ [tài liệu về API Tải lên nối tiếp](https://developers.facebook.com/docs/graph-api/guides/upload).

Với API Tải lên nối tiếp, bạn có thể tải các file lớn lên đồ thị mạng xã hội của Meta và tiếp tục phiên tải lên bị gián đoạn mà không cần bắt đầu lại. Sau khi tải lên, bạn có thể đăng file.

Tài liệu tham khảo về các điểm cuối hỗ trợ tên người dùng của file tải lên sẽ cho biết điểm cuối đó có hỗ trợ tên người dùng do API Tải lên nối tiếp trả về hay không.

### Trước khi bạn bắt đầu

Hướng dẫn này giả định rằng bạn đã đọc phần [Tổng quan về API Đồ thị](https://developers.facebook.com/docs/graph-api/overview) và hướng dẫn [Phát triển trên Meta](https://developers.facebook.com/documentation/development), cũng như thực hiện các hành động cần thiết để phát triển trên Meta.

Bạn sẽ cần:

* ID ứng dụng trên Meta
* Một file ở một trong các định dạng sau:
  + `pdf`
  + `jpeg`
  + `jpg`
  + `png`
  + `mp4`
* Mã truy cập người dùng

## Bước 1: Bắt đầu phiên tải lên

Để bắt đầu phiên tải lên, hãy gửi yêu cầu `POST` đến điểm cuối `/<APP_ID>/uploads`, trong đó `<APP_ID>` là Meta ID của ứng dụng kèm theo các thông số bắt buộc sau đây:

* `file_name` - tên file
* `file_length` - kích thước file tính bằng byte
* `file_type` - Loại MIME của file. Các giá trị hợp lệ là `application/pdf`, `image/jpeg`, `image/jpg`, `image/png` và `video/mp4`

#### Cú pháp yêu cầu

*Được định dạng để dễ đọc.*

```
curl -i -X POST "https://graph.facebook.com/v25.0/<APP\_ID>/uploads
?file\_name=<FILE\_NAME>
&file\_length=<FILE\_LENGTH>
&file\_type=<FILE\_TYPE>
&access\_token=<USER\_ACCESS\_TOKEN>"
```

Sau khi thành công, ứng dụng của bạn sẽ nhận được phản hồi JSON chứa ID phiên tải lên.

```
{
"id": "upload:<UPLOAD\_SESSION\_ID>"
}
```

## Bước 2: Bắt đầu tải lên

Bắt đầu tải file lên bằng cách gửi yêu cầu `POST` đến điểm cuối `/upload:<UPLOAD_SESSION_ID>` và đặt `file_offset` dưới đây thành `0`.

#### Cú pháp yêu cầu

```
curl -i -X POST "https://graph.facebook.com/v25.0/upload:<UPLOAD\_SESSION\_ID>"
--header "Authorization: OAuth <USER\_ACCESS\_TOKEN>"
--header "file\_offset: 0"
--data-binary @<FILE\_NAME>
```

Bạn phải thêm mã truy cập vào tiêu đề. Nếu không, lệnh gọi sẽ không thành công.

Khi thành công, ứng dụng sẽ nhận được tên người dùng file để bạn sử dụng trong lệnh gọi API nhằm đăng file lên điểm cuối của mình.

```
{
"h": "<UPLOADED\_FILE\_HANDLE>"
}
```

#### Phản hồi mẫu

```
{    "h": "2:c2FtcGxl..."}
```

### Tiếp tục phiên tải lên bị gián đoạn

Nếu bạn đã bắt đầu một phiên tải lên nhưng phiên đó kéo dài hơn dự kiến hoặc bị gián đoạn, hãy gửi yêu cầu `GET` đến điểm cuối `/upload:<UPLOAD_SESSION_ID>` từ [Bước 1](https://developers.facebook.com/documentation/video-api/guides/publishing#step-1).

```
curl -i -X GET "https://graph.facebook.com/v25.0/upload:<UPLOAD\_SESSION\_ID>"
--header "Authorization: OAuth <USER\_ACCESS\_TOKEN>"
```

Sau khi thành công, ứng dụng của bạn sẽ nhận được phản hồi JSON chứa giá trị `file_offset`. Bạn có thể dùng giá trị này để tiếp tục quy trình tải lên từ điểm gián đoạn.

```
{
"id": "upload:<UPLOAD\_SESSION\_ID>"
"file\_offset": "<FILE\_OFFSET>"
}
```

Gửi yêu cầu `POST` khác, giống như bạn đã gửi trong [Bước 2](https://developers.facebook.com/documentation/video-api/guides/publishing#step-2), với `file_offset` được đặt thành giá trị `file_offset` mà bạn vừa nhận được. Thao tác này sẽ tiếp tục quy trình tải lên từ điểm gián đoạn.

```
curl -i -X POST "https://graph.facebook.com/v25.0/upload:<UPLOAD\_SESSION\_ID>"
--header "Authorization: OAuth <USER\_ACCESS\_TOKEN>"
--header "file\_offset: <FILE\_OFFSET>"
--data-binary @<FILE\_NAME>
```

## Bước tiếp theo

* Truy cập [tài liệu về API Video](https://developers.facebook.com/documentation/video-api/guides/publishing) để đăng video lên Trang Facebook.
