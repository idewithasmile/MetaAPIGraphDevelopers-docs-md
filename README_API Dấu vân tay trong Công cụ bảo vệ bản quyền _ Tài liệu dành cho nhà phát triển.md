---
source: API Dấu vân tay trong Công cụ bảo vệ bản quyền _ Tài liệu dành cho nhà phát triển.html
extracted: 2026-06-26
---

The content on this page has been translated from English into another language using AI. The AI translated content may contain errors, omissions, or unintended meanings. Since AI translated language may be inaccurate or unclear, you may refer to the [original source content in English](https://developers.facebook.com/documentation/video-api/media-fingerprint-api#) for this page to review the intended guidance.

Was this helpful?

# API Dấu vân tay trong Công cụ bảo vệ bản quyền

Updated: 17 Tháng 4, 2026

Với API Dấu vân tay trong Công cụ bảo vệ bản quyền, đối tác có thể bảo vệ quyền sở hữu nội dung âm thanh hoặc video gốc của mình mà không cần gửi file tham chiếu thực tế cho Meta bằng cách tạo dấu vân tay cho file phương tiện.

### Quyền

API được mô tả trong hướng dẫn này chỉ dành cho những đối tác sử dụng công cụ [Công cụ bảo vệ bản quyền⁠](https://www.facebook.com/rights_manager) của Meta.

## Tạo và giữ quyền tác giả dấu vân tay phương tiện

Chỉ những Trang đã hoàn tất quy trình đăng ký mới có thể sử dụng API Dấu vân tay của Công cụ bảo vệ bản quyền. Sau khi được phê duyệt, bạn có thể liên hệ với Người quản lý giải pháp đối tác để yêu cầu quyền truy cập vào API này.

Cách tạo và giữ quyền tác giả Dấu vân tay phương tiện:

- Tạo Dấu vân tay phương tiện cho một file phương tiện bằng cách sử dụng tệp nhị phân tạo dấu vân tay.
- Tạo đối tượng `media_fingerprint` và lấy ID dấu vân tay file phương tiện.
- Sử dụng API Công cụ bảo vệ bản quyền để giữ quyền tác giả Dấu vân tay phương tiện.

Lưu ý: Vân tay sẽ chỉ được giám sát sau khi đối tượng `media_fingerprint` có bản quyền. [Hướng dẫn về API Công cụ bảo vệ bản quyền](https://developers.facebook.com/documentation/video-api/graph-api/rights-manager-api) có nêu cách thực hiện việc này.

## Tạo dấu vân tay cho file phương tiện

Facebook cung cấp một tệp nhị phân để tạo dấu vân tay cho các file phương tiện của người dùng được lưu trữ tại chỗ. Quy trình tạo dấu vân tay hoàn toàn tách biệt với quy trình tải lên Công cụ bảo vệ bản quyền. Hiện tại, file nhị phân này không ở dạng công khai và người dùng cần liên hệ với Facebook để có được file nhị phân và DockerFile.

### Sử dụng tệp nhị phân tạo dấu vân tay

#### 1. Đảm bảo `Docker` được cài đặt và hoạt động: (https://www.docker.com/get-started).

```
$ docker load < docker-ridge.tar.gz
```

#### 2. Khởi chạy vùng chứa Docker để tạo dấu vân tay. Bạn hẳn đã có vị trí của file phương tiện (ví dụ: `media/local/folder`):

* **Lựa chọn 1:** Chạy lệnh mặc định để tạo dấu vân tay cho tất cả file phương tiện trong **/media/local/folder**.
    

  ```
  $ docker run -i -v /media/local/folder:/medias docker-ridge
  ```
* **Lựa chọn 2:** Ghi đè lệnh mặc định để tạo dấu vân tay cho mọi file phương tiện trong **/media/local/folder**. Với lựa chọn này, bạn có thể tạo dấu vân tay cho các loại file phương tiện cụ thể (ví dụ: .mp4) hoặc điều chỉnh lệnh để phù hợp với yêu cầu của mình.
    

  ```
  $ docker run -i -v /media/local/folder:/medias docker-ridge /bin/bash -c '/ridge/ridge\_make /medias/\*.mp4
  ```

#### 3. Xác minh rằng các file dấu vân tay `(.rdm)` đã được tạo thành công tại `/media/local/folder`

## Điểm cuối `media_fingerprint`

Với điểm cuối [`media_fingerprint`](https://developers.facebook.com/docs/graph-api/reference/media-fingerprint#Creating), bạn có thể tải file Dấu vân tay phương tiện lên, chỉ định siêu dữ liệu cho dấu vân tay, cũng như tạo và cập nhật đối tượng `media_fingerprint`.

Hướng dẫn này trình bày các hướng dẫn về cách đọc, tạo, cập nhật và xóa Dấu vân tay phương tiện. Bạn cũng có thể tìm thêm thông tin chi tiết trong [tài liệu chính thức dành cho nhà phát triển](https://developers.facebook.com/docs/graph-api/reference/media-fingerprint). Trong hướng dẫn bên dưới, điểm cuối `POST/` và `GET/` được liên kết với tài liệu tương ứng.

## Tạo dấu vân tay cho file phương tiện

Bạn có thể tạo Dấu vân tay file phương tiện bằng cách gửi yêu cầu [`POST/{page_id}/media_fingerprints`](https://developers.facebook.com/docs/graph-api/reference/page/media_fingerprints#Creating).

Mỗi `media_fingerprint` có một `fingerprint_content_type`, `title` và `metadata`. Có 4 `fingerprint_content_type` riêng biệt. Bạn có thể cung cấp siêu dữ liệu khác nhau cho từng video.

Nội dung âm thanh:

* `SONGTRACK`: Loại được dùng cho nội dung âm thanh. Thẻ này yêu cầu tên `'artist'` và `'album'` được chỉ định làm siêu dữ liệu.

Nội dung video:

* `EPISODE`: Loại được dùng cho nội dung theo tập. Thẻ này yêu cầu tên `'season'` và `'episode'` được chỉ định làm siêu dữ liệu.
* `MOVIE`: Loại được dùng cho nội dung phim. Thẻ này yêu cầu một `'description'` được chỉ định làm siêu dữ liệu.
* `OTHER`: Loại được dùng cho nội dung video. Thẻ này yêu cầu một `'description'` được chỉ định làm siêu dữ liệu.

Vân tay cũng có thể có trường `universal_content_id` không bắt buộc.

* `universal_content_id`: Có thể dùng ID duy nhất này để quản lý dấu vân tay trên một trang. Facebook sẽ không sử dụng trường này trong nội bộ. Ví dụ: bạn có thể cung cấp Mã ghi âm theo tiêu chuẩn quốc tế (ISRC) cho dấu vân tay âm thanh.

```
curl \
-X POST \
"https://graph.facebook.com/v21.0/54321/media\_fingerprints" \
-F "access\_token={}" \
-F "source=@local/folder/example\_fingerprint.mp4.rdm" \
-F "title=Example Title"
-F "fingerprint\_content\_type=EPISODE" \
-F "metadata={'episode':'Episode Title','season':'1'}"
-F "universal\_content\_id=xxx-yyy-zzz" \
Return values: Media Fingerprint ID.
{"id":"2121850941372427"}
```

* Lưu ý: Trong ví dụ ở trên, 54321 là ID Trang cho Trang Công cụ bảo vệ bản quyền của bạn.

## Giữ quyền tác giả dấu vân tay phương tiện

Bạn có thể giữ quyền tác giả đối với một Dấu vân tay phương tiện bằng cách tạo yêu cầu [`/POST/{page_id}/video_copyrights`](https://developers.facebook.com/documentation/video-api/graph-api/rights-manager-api#copyrightvideo).

Dấu vân tay phương tiện chỉ được Công cụ bảo vệ bản quyền giám sát để bảo vệ sau khi có bản quyền. Để tìm hiểu cách áp dụng quy tắc bản quyền và quy cách về quyền sở hữu, vui lòng tham khảo [Hướng dẫn về API Công cụ bảo vệ bản quyền](https://developers.facebook.com/documentation/video-api/graph-api/rights-manager-api).

```
curl \
-X POST \
"https://graph.facebook.com/v21.0/54321/video\_copyrights" \
-F "access\_token={}" \
-F "copyright\_content\_id=2121850941372427" \
-F "monitoring\_type=VIDEO\_ONLY" \
-F "whitelisted\_ids=[139577256378818]" \
-F "ownership\_countries=['US','CA']" \
Return values: Video Copyright ID.
{"id":"576425925865327"}
```

* Lưu ý: Trong ví dụ trên, `copyright_content_id` (2121850941372427) là ID dấu vân tay file phương tiện đã tạo biểu thị dấu vân tay được bảo hộ bản quyền. Đây là ID được trả về khi tạo dấu vân tay file phương tiện như mô tả ở trên. 54321 là ID Trang.

## Đọc dấu vân tay file phương tiện

Bạn có thể gửi yêu cầu [`GET/{media_fingerprint_id}`](https://developers.facebook.com/docs/graph-api/reference/media-fingerprint#Reading) để biết thêm thông tin về Dấu vân tay phương tiện có ID cụ thể.

```
curl \
-X GET \
"https://graph.facebook.com/v21.0/2121850941372427
?fields=title&access\_token={}"
Return values: Requested metadata.
{"title":"Example Title"}
```

* Lưu ý: Trong ví dụ trên, 2121850941372427 là ID dấu vân tay file phương tiện.

## Đọc dấu vân tay phương tiện được liên kết với Trang

Bạn có thể gửi yêu cầu [`GET/{page_id}/media_fingerprints`⁠](https://developers.internmc.facebook.com/docs/graph-api/reference/page/media_fingerprints#Reading) để lấy thông tin về Dấu vân tay phương tiện liên kết với Trang cụ thể.

```
curl \
-X GET \
"https://graph.facebook.com/v21.0/54321/media\_fingerprints
?fields=fingerprint\_content\_type,title,universal\_content\_id,metadata&access\_token={}"
Return values: List of Media Fingerprints.
{"data": [ { "id": "2856683681048240"}, ] }
```

* Lưu ý: Trong ví dụ trên, 54321 là ID Trang.

## Tra cứu Dấu vân tay phương tiện bằng ID nội dung chung (UCID) được liên kết

Bạn có thể gửi yêu cầu [`GET/{page_id}/media_fingerprints?universal_content_id={ucid}`⁠](https://developers.internmc.facebook.com/docs/graph-api/reference/page/media_fingerprints#Reading) để lấy thông tin về Dấu vân tay phương tiện liên kết với Trang cụ thể bằng UCID được cung cấp.

```
curl \
-X GET \
"https://graph.facebook.com/v21.0/54321/media\_fingerprints
?universal\_content\_id=22222&fields=title&access\_token={}"
Return values: List of Media Fingerprints.
{"data": [ { "id": "2856683681048240"}, ] }
```

* Lưu ý: Trong ví dụ ở trên, 222222 là UCID (và 54321 là ID Trang).

## Cập nhật dấu vân tay file phương tiện

Bạn có thể gửi yêu cầu [`POST/{media_fingerprint_id}`](https://developers.facebook.com/docs/graph-api/reference/media-fingerprint#Updating) để cập nhật cả thông tin liên kết với Dấu vân tay file phương tiện hiện có và file nguồn của dấu vân tay.

### Cập nhật siêu dữ liệu

Bạn có thể cập nhật các thông số `metadata`, `title` và `universal_content_id` cho Dấu vân tay file phương tiện. Các bước này giống hệt như được mô tả trong hướng dẫn tạo Dấu vân tay file phương tiện ở trên.

```
curl \
-X POST \
"https://graph.facebook.com/v21.0/2121850941372427" \
-F "access\_token={}" \
-F "universal\_content\_id=new-id" \
-F "title=New Title" \
-F "metadata={'description': 'new description'}" \
Return values: boolean flag indicating success.
{success: true}
```

* Lưu ý: Trong ví dụ trên, 2121850941372427 là ID dấu vân tay file phương tiện cần cập nhật.

Bạn cần lưu ý rằng nội dung file phương tiện chỉ có dấu vân tay không được cập nhật tự động. Để tận dụng các tính năng mới trong tệp nhị phân tạo dấu vân tay hoặc thuật toán so khớp, bạn cần cập nhật nguồn dấu vân tay thông qua điểm cuối này. Khi đó, bạn có thể:

* Duy trì Thư viện tham chiếu gọn gàng, dễ tìm kiếm - Bằng cách cập nhật file phương tiện hoặc siêu dữ liệu khi cần thiết, bạn có thể có một file duy nhất, thay vì nhiều file tham chiếu cho cùng một nội dung.
* Đảm bảo bảo vệ nội dung một cách tối ưu - Nếu có những điểm cải tiến về công nghệ so khớp hoặc tệp nhị phân dấu vân tay, bạn có thể thay thế các file dấu vân tay đã gửi trước đây bằng các file mới sử dụng công nghệ so khớp cập nhật nhất.

Nếu vào bất cứ lúc nào, bạn phải cập nhật chỉ dấu vân tay do những cải tiến về nhị phân hoặc thuật toán, Facebook sẽ thông báo trước cho bạn để bạn có thể cập nhật file trước khi thay đổi có hiệu lực.

### Cập nhật nguồn dấu vân tay

Thông số `source` là file dấu vân tay `(.rdm)`, được tạo lại từ cùng nội dung file phương tiện với file nhị phân mới nhất mà bạn có quyền truy cập. Khi cập nhật nguồn dấu vân tay, bạn có thể đảm bảo áp dụng công nghệ so khớp mới nhất của Facebook cho nội dung dấu vân tay của mình.

Hướng dẫn tạo file dấu vân tay từ nội dung file phương tiện của bạn được nêu chi tiết ở trên trong hướng dẫn  [về cách sử dụng tệp nhị phân tạo dấu vân tay](https://developers.facebook.com/documentation/video-api/media-fingerprint-api#mediafingerprintgeneration).

```
curl \
-X POST \
"https://graph.facebook.com/v21.0/2121850941372427" \
-F "access\_token={}" \
-F "source=@new\_fingerprint\_file\_path.rdm" \
Return values: boolean flag indicating success.
{success: true}
```

* Lưu ý: Trong ví dụ trên, 2121850941372427 là ID dấu vân tay file phương tiện cần cập nhật.

