---
source: Tải file hoặc video lên - API Video.html
extracted: 2026-06-26
---

Trên Trang này

[Tải file lên](https://developers.facebook.com/docs/graph-api/guides/upload#t-i-file-l-n)

[Bước 1: Bắt đầu phiên tải lên](https://developers.facebook.com/docs/graph-api/guides/upload#step-1)

[Bước 2: Bắt đầu tải lên](https://developers.facebook.com/docs/graph-api/guides/upload#step-2)

[Tiếp tục phiên tải lên bị gián đoạn](https://developers.facebook.com/docs/graph-api/guides/upload#ti-p-t-c-phi-n-t-i-l-n-b--gi-n--o-n)

[Các bước tiếp theo](https://developers.facebook.com/docs/graph-api/guides/upload#c-c-b--c-ti-p-theo)

# Tải file lên

Với API Tải lên nối tiếp, bạn có thể tải các file lớn lên đồ thị mạng xã hội của Meta và tiếp tục phiên tải lên bị gián đoạn mà không cần bắt đầu lại. Sau khi tải lên, bạn có thể đăng file.

Tài liệu tham khảo về các điểm cuối hỗ trợ tên người dùng của file tải lên sẽ cho biết điểm cuối đó có hỗ trợ tên người dùng do API Tải lên nối tiếp trả về hay không.

### Trước khi bắt đầu

Hướng dẫn này giả định rằng bạn đã đọc phần [Tổng quan về API Đồ thị](https://developers.facebook.com/docs/graph-api/overview) và hướng dẫn [Phát triển trên Meta](https://developers.facebook.com/docs/development), cũng như thực hiện các hành động cần thiết để phát triển trên Meta.

Bạn cần có:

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
v25.0
```

Sau khi thành công, ứng dụng của bạn sẽ nhận được phản hồi JSON chứa ID phiên tải lên.

```
{
"id": "upload:<UPLOAD\_SESSION\_ID>"
}
```

## Bước 2: Bắt đầu tải lên

Bắt đầu tải file lên bằng cách gửi yêu cầu `POST` đến điểm cuối `/upload:<UPLOAD_SESSION_ID>` với `file_offset` dưới đây được đặt thành `0`.

#### Cú pháp yêu cầu

```
v25.0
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
{
"h": "2:c2FtcGxl..."
}
```

### Tiếp tục phiên tải lên bị gián đoạn

Nếu bạn đã bắt đầu một phiên tải lên nhưng phiên đó kéo dài hơn dự kiến hoặc bị gián đoạn, hãy gửi yêu cầu `GET` đến điểm cuối `/upload:<UPLOAD_SESSION_ID>` từ [Bước 1](https://developers.facebook.com/docs/graph-api/guides/upload#step-1).

```
v25.0
```

Sau khi thành công, ứng dụng của bạn sẽ nhận được phản hồi JSON chứa giá trị `file_offset`. Bạn có thể dùng giá trị này để tiếp tục quy trình tải lên từ điểm gián đoạn.

```
{
"id": "upload:<UPLOAD\_SESSION\_ID>"
"file\_offset": "<FILE\_OFFSET>"
}
```

Gửi yêu cầu `POST` khác, giống như bạn đã gửi trong [Bước 2](https://developers.facebook.com/docs/graph-api/guides/upload#step-2), với `file_offset` được đặt thành giá trị `file_offset` mà bạn vừa nhận được. Thao tác này sẽ tiếp tục quy trình tải lên từ điểm gián đoạn.

```
v25.0
```

## Các bước tiếp theo

* Truy cập [tài liệu về API Video](https://developers.facebook.com/docs/video-api/guides/publishing) để đăng video lên Trang Facebook.

Trên Trang này

[Tải file lên](https://developers.facebook.com/docs/graph-api/guides/upload#t-i-file-l-n)

[Bước 1: Bắt đầu phiên tải lên](https://developers.facebook.com/docs/graph-api/guides/upload#step-1)

[Bước 2: Bắt đầu tải lên](https://developers.facebook.com/docs/graph-api/guides/upload#step-2)

[Tiếp tục phiên tải lên bị gián đoạn](https://developers.facebook.com/docs/graph-api/guides/upload#ti-p-t-c-phi-n-t-i-l-n-b--gi-n--o-n)

[Các bước tiếp theo](https://developers.facebook.com/docs/graph-api/guides/upload#c-c-b--c-ti-p-theo)

