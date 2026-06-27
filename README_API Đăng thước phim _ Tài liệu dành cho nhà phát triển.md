---
source: API Đăng thước phim _ Tài liệu dành cho nhà phát triển.html
extracted: 2026-06-26
---

The content on this page has been translated from English into another language using AI. The AI translated content may contain errors, omissions, or unintended meanings. Since AI translated language may be inaccurate or unclear, you may refer to the [original source content in English](https://developers.facebook.com/documentation/video-api/guides/reels-publishing#) for this page to review the intended guidance.

Was this helpful?

# API Đăng thước phim

Updated: 5 Tháng 5, 2026

Tài liệu này giải thích cách đăng thước phim trên Trang Facebook. Để đăng một thước phim trên Trang Facebook, bạn sẽ:

- Khởi tạo phiên tải lên để tải thước phim của bạn lên máy chủ của Meta
- Tải thước phim lên
- Đăng thước phim lên Trang Facebook

* Bạn có thể tùy ý mời một cộng tác viên đăng thước phim trên Trang Facebook của họ.

#### Thông báo về tính năng chia sẻ

Khi tải thước phim lên bằng ứng dụng của bạn, người dùng ứng dụng cần được cung cấp thông tin tiết lộ và các lựa chọn để kiểm soát cách Thước phim của họ được sử dụng trên Facebook.

#### Quyền riêng tư/Ai có thể xem nội dung này?

Người dùng ứng dụng có thể chọn đối tượng cho thước phim của mình. Lựa chọn này sẽ tương ứng với thông số quyền riêng tư ở bước đăng. Thao tác đăng lên Trang có phạm vi công khai ngầm và chỉ nên dùng tùy chọn "Công khai".

#### Giới hạn

* Bạn chỉ có thể đăng Thước phim lên Trang Facebook
* Bạn chỉ có thể đăng chéo Thước phim lên Trang Facebook

#### Giới hạn tốc độ

Mỗi API Thước phim chỉ có thể đăng 30 bài viết qua API trong vòng 24 giờ liên tục. Giới hạn này được thực thi đối với điểm cuối `POST /{page_id}/video_reels` khi tìm cách đăng một thước phim. Ứng dụng của bạn cũng nên thực thi giới hạn tốc độ đăng này, đặc biệt nếu ứng dụng đó cho phép người dùng ứng dụng lên lịch đăng bài trong tương lai.

*Mẫu mô phỏng thông tin công khai về tính năng chia sẻ*

![](./API Đăng thước phim _ Tài liệu dành cho nhà phát triển_files/299692207_789876818817443_2233519248934922026_n.png)

## Trước khi bắt đầu

Bạn sẽ cần:

* Mã truy cập Trang do người dùng ứng dụng có thể thực hiện tác vụ `CREATE_CONTENT` trên Trang đó yêu cầu
* Người dùng ứng dụng phải cấp cho ứng dụng của bạn các quyền sau qua phương thức Đăng nhập bằng Facebook:
  + `pages_show_list`
  + `pages_read_engagement`
  + `pages_manage_posts`
* File video chứa thước phim của bạn

### Thông số video

| Thuộc tính | Quy cách |
| --- | --- |
| Loại file | .mp4 (khuyên dùng) |
| Tỷ lệ khung hình | 9 x 16 |
| Giải pháp | 1080 x 1920 pixel (khuyên dùng). Tối thiểu là 540 x 960 pixel |
| Tốc độ khung hình | 24 đến 60 khung hình/giây |
| Khoảng thời gian | 3 đến 90 giây.  Thước phim được đăng dưới dạng tin trên Trang Facebook không được vượt quá 60 giây. |
| Cài đặt video | * Nén màu sắc 4:2:0 * Nhóm hình ảnh (GOP) đóng (2-5 giây) * Nén - H.264, H.265 (VP9, AV1 cũng được hỗ trợ)  * Tốc độ khung hình cố định * Quét lũy tiến |
| Cài đặt âm thanh | * Tốc độ bit âm thanh - 128 kb/giây trở lên * Kênh - Stereo  * Codec - AAC Độ phức tạp thấp * Tốc độ lấy mẫu - 48 kHz |

## Bước 1: Khởi tạo phiên tải lên

Để có thể đăng video lên Trang Facebook, trước tiên, bạn phải tải video đó lên đồ thị mạng xã hội của Meta. Bạn sẽ cần khởi tạo một phiên tải video lên để bắt đầu quy trình tải lên. Để bắt đầu một phiên tải lên, hãy gửi yêu cầu `POST` đến điểm cuối `/page-id/video_reels`, trong đó ***page-id*** là ID Trang Facebook của bạn và đặt thông số `upload_phase` là `start`.

Đảm bảo máy chủ lưu trữ là ***`graph.facebook.com`***.

#### Yêu cầu mẫu

*Được định dạng để dễ đọc. Thay thế **\*in đậm**\*, **\*giá trị in nghiêng**\*, chẳng hạn như **\*page\_access\_token**\*, bằng các giá trị của bạn.*

```
curl -X POST "https://graph.facebook.com/v25.0/Your\_page\_id/video\_reels" \
-H "Content-Type: application/json" \
-d '{
"upload\_phase":"start",
"access\_token":"Your\_page\_access\_token"
}'
```

Khi thành công, ứng dụng của bạn sẽ nhận được ID video và URL đến video. Bạn sẽ sử dụng ID video này trong các bước tiếp theo.

```
{
"video\_id": "video-id",
"upload\_url": "https://rupload.facebook.com/video-upload/video-id",
}
```

## Bước 2: Tải video lên

Hầu hết lệnh gọi API Đồ thị đều sử dụng máy chủ lưu trữ graph.facebook.com. Tuy nhiên, lệnh gọi để tải video lên cho thước phim sử dụng ***`rupload.facebook.com`***.

Hệ thống hỗ trợ các nguồn file sau đây cho file video được tải lên:

* File trên máy tính của bạn
* File được lưu trữ trên một máy chủ công khai, chẳng hạn như CDN

### Tải file trên máy lên

Để khởi tạo quá trình tải tài sản video lên, hãy gửi yêu cầu `POST` bằng cách dùng application/octet-stream làm loại nội dung đến điểm cuối `/video-upload/`***`video-id`***, trong đó ***video-id*** là ID ở Bước 1, `offset` được đặt là byte đầu tiên được tải lên (nhìn chung là `0`) và `file_size` được đặt là kích thước file (tính bằng byte).

Đảm bảo máy chủ lưu trữ là ***`rupload.facebook.com`***.

**Tài liệu tham khảo nhanh về cách tải thước phim video lên**

#### Yêu cầu mẫu

*Được định dạng để dễ đọc. Thay thế **\*in đậm**\*, **\*giá trị in nghiêng**\*, chẳng hạn như **\*page\_access\_token**\*, bằng các giá trị của bạn.*

```
curl -X POST "https://rupload.facebook.com/video-upload/v25.0/video-id" \
-H "Authorization: OAuth Your\_page\_access\_token" \
-H "offset: 0" \
-H "file\_size: Your\_file\_size\_in\_bytes" \
--data-binary "@my\_video\_file.mp4"
```

### Tải file được lưu trữ lên

Để tải file được lưu trữ lên, hãy gửi yêu cầu `POST` đến điểm cuối `/video-upload/`***`video-id`***, trong đó ***video-id*** là ID được trả về trong Bước 1 và `file_url` được đặt là URL của file được lưu trữ.

Đảm bảo máy chủ lưu trữ là ***`rupload.facebook.com`***.

Giờ đây, API này sẽ từ chối file được lưu trữ trên các trang web hạn chế quyền truy cập qua robots.txt. Nhà phát triển cần đảm bảo rằng trang web lưu trữ cho phép tác nhân người dùng “facebookexternalhit/1.1 (+http://www.facebook.com/externalhit\_uatext.php)” tìm nạp file được lưu trữ.

Các file được lưu trữ trên Meta CDN (ví dụ: URL fbcdn) sẽ bị từ chối. Thay vào đó, nhà phát triển có thể sử dụng tính năng đăng chéo để đăng video lên nhiều trang mà không cần tải video lên từng trang. Hãy tham khảo [hướng dẫn chi tiết](https://developers.facebook.com/documentation/video-api/guides/crossposting) của chúng tôi về cách đăng chéo.

#### Yêu cầu mẫu

*Được định dạng để dễ đọc. Thay thế **\*in đậm**\*, **\*giá trị in nghiêng**\*, chẳng hạn như **\*page\_access\_token**\*, bằng các giá trị của bạn.*

```
curl -X POST "https://rupload.facebook.com/video-upload/v25.0/video\_id" \
-H "Authorization: OAuth Your\_page\_access\_token" \
-H "file\_url: https://some.cdn.url/video.mp4"
```

### Phản hồi mẫu khi tải lên

Nếu bạn tải lên thành công, ứng dụng sẽ nhận được đối tượng JSON với `success` được đặt thành `true`.

```
{"success": true}
```

### Lấy trạng thái tải lên

Để lấy trạng thái của video, hãy gửi yêu cầu `GET` đến điểm cuối `/``video-id`, trong đó `video-id` là ID từ bước khởi tạo và `fields` được đặt thành `status`.

Đảm bảo máy chủ lưu trữ là `graph.facebook.com`.

#### Yêu cầu mẫu

```
curl -X GET "https://graph.facebook.com/v25.0/video-id?fields=status
&access\_token=Your\_page\_access\_token"
```

Khi thành công, ứng dụng của bạn sẽ nhận được một đối tượng JSON có chứa thông tin trạng thái bao gồm các giai đoạn xử lý, tải lên và đăng cũng như trạng thái video.

**Tài liệu tham khảo nhanh về trạng thái video**

Nếu bạn không thể tải lên lại, hãy thử lại từ Bước 1.

##### Phản hồi mẫu có lỗi xử lý

```
{  "status": {    "video\_status": "processing",    "uploading\_phase": {      "status": "complete",    },    "processing\_phase": {      "status": "not\_started",      "error": {        "message": "Resolution too low. Video must have a minimum resolution of 540p."      }    }    "publishing\_phase": {      "status": "not\_started",    }  }}
```

##### Phản hồi mẫu cho quá trình tải lên bị gián đoạn

```
{  "status": {    "video\_status": "processing",    "uploading\_phase": {      "status": "in\_progress",      "bytes\_transfered": 50002    }    "processing\_phase": {      "status": "not\_started"    }    "publishing\_phase": {      "status": "not\_started",    }  }}
```

| Loại lỗi | Thông báo lỗi | Giải pháp đề xuất |
| --- | --- | --- |
| OffsetInvalidError | Vị trí bắt đầu yêu cầu không hợp lệ | Đặt thông số "offset" thành giá trị `bytes_transfered` được trả về trong trường `status` của điểm cuối Video |
| PartialRequestError | Yêu cầu không đầy đủ (không khớp với kích thước file) | Hãy kiểm tra kích thước file và thử tải lên lại. |
| ProcessingFailedError | Không xử lý được yêu cầu | Vui lòng thử tải lên lại. Đảm bảo video đáp ứng tất cả các yêu cầu. Nếu không tải lên được, hãy khởi tạo một phiên tải lên mới. |

### Tiếp tục quá trình tải lên bị gián đoạn

Nếu quá trình tải video lên bị gián đoạn, bạn có thể tiếp tục quá trình này.

Để tiếp tục quá trình tải lên, hãy gửi yêu cầu POST khác đến điểm cuối `/video-upload/video-id` và sử dụng giá trị của `upload_phase.bytes_transfered` làm giá trị của `offset`.

## Bước 3: Đăng thước phim

Để kết thúc phiên tải lên và đăng video, hãy gửi yêu cầu `POST`  đến điểm cuối `/`***`page-id`***`/video_reels`. Bạn cũng có thể thêm bất kỳ trường bổ sung nào, chẳng hạn như `description` (có thể chứa hashtag) và `title`.

Đảm bảo máy chủ lưu trữ là ***`graph.facebook.com`***.

**Tài liệu tham khảo nhanh về cách đăng Thước phim video trên Trang**

#### Yêu cầu mẫu

*Được định dạng để dễ đọc. Thay thế **\*in đậm**\*, **\*giá trị in nghiêng**\*, chẳng hạn như **\*page\_access\_token**\*, bằng các giá trị của bạn.*

```
curl -X POST "https://graph.facebook.com/v25.0/page-id/video\_reels
?access\_token=Your\_page\_access\_token&video\_id=video-id&upload\_phase=finish
&video\_state=PUBLISHED
&description=What a beautiful day! #sunnyand72"
```

Nếu thành công, ứng dụng của bạn sẽ nhận được đối tượng JSON có `success` được đặt là `true`.

```
{"success": true}
```

### Lấy danh sách thước phim

Để lấy danh sách tất cả thước phim được đăng trên Trang Facebook của bạn, hãy gửi yêu cầu `GET` đến điểm cuối `/`***`page-id`***`/video_reels`.

Đảm bảo máy chủ lưu trữ là ***`graph.facebook.com`*** cho lệnh gọi API này.

**Lưu ý:** Khi sử dụng `since` và `until` trong yêu cầu `GET`, ngày của `until` phải sau ngày của `since`. Ví dụ: nếu `since` là `2023-01-31`, `until` phải đến sau `2023-01-31`. Bạn có thể sử dụng cả hai thông số hoặc chỉ sử dụng một thông số. Định dạng ngày có thể là bất kỳ định dạng nào sau đây:

* `today`, `yesterday`
* Mốc thời gian bắt đầu của hệ thống (1676057525)
* `yyyy-mm-dd` (2023-1-31)

```
curl -X GET "https://graph.facebook.com/v25.0/page-id/video\_reels?access\_token=Your\_page\_access\_token"
```

Khi thành công, ứng dụng của bạn sẽ nhận được một đối tượng JSON chứa thông tin về thước phim đã đăng, chẳng hạn như ID video và thời gian đăng.

```
{
"data": [
{
"updated\_time": "unix\_timestamp",
"id": "video-1-id"
},
{
"description": "sample\_description",
"updated\_time": "unix\_timestamp",
"id": "video-2-id"
},
...
]
}
```

## Mời cộng tác viên

Mời một người - **cộng tác viên** - đăng thước phim của bạn lên Trang Facebook của họ.

Để đăng một thước phim trên Trang Facebook của cộng tác viên, bạn sẽ mời cộng tác viên đó đăng thước phim của bạn trên Trang Facebook của họ. Khi họ chấp nhận lời mời, thước phim sẽ lập tức được đăng trên Trang Facebook của họ nếu thước phim đã được đăng hoặc sẽ được đăng trên Trang của họ khi bạn đăng thước phim trên Trang của mình.

Bạn sẽ cần:

* ID Trang Facebook của cộng tác viên (đối với Trải nghiệm Trang mới, hãy sử dụng ID Trang của đại diện)
* ID của Video mà bạn muốn chia sẻ với cộng tác viên

#### Giới hạn

* Bạn chỉ có thể gửi 10 lời mời cộng tác viên cho mỗi Trang trong vòng 24 giờ
* Bạn chỉ có thể đăng Thước phim lên các Trang Facebook khác

### Gửi lời mời

Để mời cộng tác viên đăng thước phim của bạn trên Trang Facebook của họ, hãy gửi yêu cầu `POST` đến điểm cuối `/`***`video-id`***`/collaborators` với thông số `target_id` được đặt thành ID Trang Facebook của cộng tác viên.

*Được định dạng để dễ đọc.*

```
curl -X POST "https://graph.facebook.com/v25.0/video-id/collaborators
?target\_id=collaborators-page-id&access\_token=your-page-access-token"
```

Khi thành công, ứng dụng của bạn sẽ nhận được phản hồi JSON chứa liên kết đến lời mời và cộng tác viên sẽ nhận được thông báo mời.

#### Phản hồi mẫu

```
{
"success": true,
“collaborator\_id”: “collaborators-page-id”
“invitation\_link”: “facebook-url-for-invitation”
}
```

### Lấy trạng thái lời mời

Để lấy trạng thái của lời mời bạn đã gửi, hãy gửi yêu cầu `GET` đến điểm cuối `/`***`video-id`***`/collaborators`.

#### Yêu cầu mẫu

*Được định dạng để dễ đọc.*

```
curl -X POST "https://graph.facebook.com/v25.0/video-id/collaborators
?access\_token=your-page-or-user--access-token"
```

Sau khi thành công, ứng dụng của bạn sẽ nhận được phản hồi JSON có trạng thái lời mời là `Accepted`, `Declined` hoặc `Pending`.

```
{
“id”: “video-id”
“name”: “collaborators-page-name”
“invite\_status”: “Accepted”
“invitation\_link”: “facebook-url-for-invitation”
}
```

## Gắn thẻ vị trí

Để tìm địa điểm cần gắn thẻ, bạn có thể sử dụng [API Tìm kiếm Trang](https://developers.facebook.com/documentation/pages-api/search-pages). Khi tìm kiếm địa điểm, chỉ có thể sử dụng những trang có vị trí hợp lệ. Khi tìm kiếm, hãy nhớ thêm trường `location` để xác minh điều này.

Để gắn thẻ vị trí trong thước phim, hãy thêm thông số `place` và `id` được trả về từ API Tìm kiếm Trang vào lệnh gọi đăng.

**Yêu cầu mẫu**

```
curl -X POST "https://graph.facebook.com/v18.0/page-id/video\_reels    ?access\_token=Your\_page\_access\_token    &video\_id=video-id    &upload\_phase=finish    &video\_state=PUBLISHED    &place=123456"
```

## Truy xuất thông tin bản quyền

Quá trình kiểm tra bản quyền sẽ chạy khi bạn tải video lên để xem video có chứa nội dung được cấp phép hay không, đồng thời giúp bạn xử lý phù hợp trước khi đăng. Các video vi phạm có thể bị hạn chế quyền truy cập hoặc phải chịu ảnh hưởng đến khả năng kiếm tiền. Để truy xuất thông tin kiểm tra bản quyền trên Thước phim, bạn phải có quyền `pages_read_engagement` trên Trang. Bạn sẽ cần ID của Video và mã truy cập Trang. Lưu ý rằng hệ thống có thể mất vài phút để hoàn tất quá trình kiểm tra bản quyền và trả về thông tin.

### Giới hạn

* Phù hợp với trường hợp tải lên API Reels
* Chỉ chủ sở hữu mới có thể xem thông tin về nội dung khớp

### Ví dụ

**Yêu cầu mẫu**

```
curl -i -X GET "https://graph.facebook.com/v18.0/VIDEO\_ID?fields=copyright\_check\_information&access\_token=ACCESS\_TOKEN"
```

**Phản hồi mẫu**

*Đang xử lý:*

```
{  "copyright\_check\_information": {        "status": {            "status": "in\_progress",        },    }}
```

*Không có kết quả trùng khớp nào:*

```
{  "copyright\_check\_information": {        "status": {            "status": "complete",            "matches\_found": false        },    }}
```

*Có kết quả trùng khớp:*

```
"copyright\_check\_information": {        "status": {            "status": "complete",            "matches\_found": true        },        "copyright\_matches": [            {                "content\_title": "Title 1",                "owner\_copyright\_policy": {                    "name": "Owner name 1",                    "actions": [                        {                            "action": "TRACK",                            "territories": "3",                            "geos": [                                "United Arab Emirates",                                "Afghanistan",                                "Antigua and Barbuda",                            ]                        }                    ]                },                "matched\_segments": [                    {                        "start\_time\_in\_seconds": 90.5,                        "duration\_in\_seconds": 35,                        "segment\_type": "AUDIO"                    }                ]            },            {                "content\_title": "Title 2",                "owner\_copyright\_policy": {                    "name": "Owner name 2",                    "actions": [                        {                            "action": "BLOCK",                            "territories": "1",                            "geos": [                                "Italy"                            ]                        }                    ]                },                "matched\_segments": [                    {                        "start\_time\_in\_seconds": 90.5,                        "duration\_in\_seconds": 35,                        "segment\_type": "AUDIO"                    }                ]            }        ]    },
```

## Mã lỗi

Mã lỗi thông thường và biện pháp giảm thiểu khả thi.

| Mã lỗi | Thông báo lỗi | Biện pháp giảm thiểu khả thi |
| --- | --- | --- |
| `100` | “error”: { “message”: “(#100) Missing parameter: {a list of missing parameters}”, “type”: “OAuthException”, “code”: 100, “fbtrace\_id”: “----“ } } | Lệnh gọi API của bạn bị thiếu một thông số bắt buộc, chẳng hạn như `upload_phase`. Truy cập vào tài liệu tham khảo về điểm cuối để đảm bảo bạn đã thêm mọi thông số bắt buộc và nhớ kiểm tra chính tả. |
| `1363040` | Video bạn đã cố tải lên có tỷ lệ khung hình không được hỗ trợ trên Facebook. Tỷ lệ khung hình cho video phải nằm trong khoảng từ 16x9 đến 9x16. Vui lòng thử tải lên video có tỷ lệ khung hình được hỗ trợ. | Tỷ lệ khung hình cho video phải nằm trong khoảng từ 16x9 đến 9x16. |
| `1363127` | Video bạn cố tải lên có độ phân giải không được hỗ trợ trên Facebook cho sản phẩm này. Vui lòng thử tải lên video có độ phân giải được hỗ trợ | Độ phân giải tối thiểu là 540 x 960 pixel. Độ phân giải khuyên dùng là 1080 x 1920 pixel. |
| `1363128` | Video mà bạn cố tải lên có thời lượng không được hỗ trợ trên Facebook cho sản phẩm này. Vui lòng thử tải lên video có thời lượng được hỗ trợ. | Thời lượng thước phim phải nằm trong khoảng từ 3 đến 90 giây. |
| `1363129` | Video bạn cố tải lên có tốc độ khung hình trung bình không được hỗ trợ trên Facebook cho sản phẩm này. Vui lòng thử tải lên video có tốc độ khung hình được hỗ trợ | Tỷ lệ khung hình của thước phim phải nằm trong khoảng từ 24 đến 60 khung hình/giây. |

## Tìm hiểu cách tùy chỉnh thước phim

Tùy chỉnh thước phim của bạn để mang đến trải nghiệm thước phim phong phú hơn cho người xem.

* [Thêm ảnh bìa tùy chỉnh cho thước phim của bạn](https://developers.facebook.com/docs/graph-api/reference/video/thumbnails#Creating)
* [Thêm nhạc bạn yêu thích vào thước phim của mình](https://developers.facebook.com/documentation/video-api/guides/music-recommendations#music-for-you)
* [Nhận đề xuất nhạc mới từ Meta](https://developers.facebook.com/documentation/video-api/guides/music-recommendations#new-music-on-facebook)
* [Nhận đề xuất nhạc từ Meta về những bản nhạc phổ biến trên Facebook](https://developers.facebook.com/documentation/video-api/guides/music-recommendations#music-popular-on-facebook)

## Xem thêm

* [Nhận thông tin chi tiết về thước phim của bạn](https://developers.facebook.com/docs/graph-api/reference/video/video_insights#reels-metrics) để theo dõi mức độ tương tác
* [Chia sẻ lên Facebook Reels từ Android](https://developers.facebook.com/documentation/android/sharing-to-reels-facebook)
* [Chia sẻ lên Facebook Reels từ iOS](https://developers.facebook.com/documentation/ios/sharing-to-reels-facebook)
* Hãy xem [Mẫu API Đăng lên Facebook Reels⁠](https://l.facebook.com/l.php?u=https%3A%2F%2Fgithub.com%2Ffbsamples%2Freels_publishing_apis%2Ftree%2Fmain%2Ffb_reels_publishing_api_sample%3Ffbclid%3DIwZXh0bgNhZW0CMTAAYnJpZBExSzB5Z1NncFlOV2RSdmdzYnNydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR5oX46nerbhju--ezqyGkPwpoP69upiX8xDwOuBrmFghwVqOf4pgBX6NZCIzQ_aem__bactJOWSAtbvLHJbYQIDw&h=AUB0HqFWbW6RQlhu3bYSF6YnVPP795TJYDSauNXKlBSOVlwvU9OAfrVzBOUN1iZWVyQf41jCgsk3nV7UFas3s7TpkjE-AU-ulrJ6mQecsx56OpVLq7zL3qD0pkBHlqfD5X6-Kw) có trên Github.
* Hãy xem [bộ sưu tập Facebook Reels trên Nền tảng API Postman⁠](https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.postman.com%2Fmeta%2Fworkspace%2Ffacebook%2Ffolder%2F23987686-8318a757-f788-40fa-a27b-e3dcfdc2f8d4%3Fctx%3Ddocumentation%26fbclid%3DIwZXh0bgNhZW0CMTAAYnJpZBExSzB5Z1NncFlOV2RSdmdzYnNydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR6jFPs6qiDRHCUY_UawEAX8b4rSZahbtNndRtJZCRbqNrT7FNnxWkQT4RHcpg_aem_Lr60aQbFVzvQOcRpmO3AhA&h=AUB0HqFWbW6RQlhu3bYSF6YnVPP795TJYDSauNXKlBSOVlwvU9OAfrVzBOUN1iZWVyQf41jCgsk3nV7UFas3s7TpkjE-AU-ulrJ6mQecsx56OpVLq7zL3qD0pkBHlqfD5X6-Kw)
* Hãy xem [bộ sưu tập dành cho Instagram Reels trên Nền tảng API Postman⁠](https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.postman.com%2Fmeta%2Fworkspace%2Finstagram%2Ffolder%2F23987686-91b95cb4-a10c-4aad-b15d-b54f2e6900e7%3Fctx%3Ddocumentation%26fbclid%3DIwZXh0bgNhZW0CMTAAYnJpZBExSzB5Z1NncFlOV2RSdmdzYnNydGMGYXBwX2lkEDIyMjAzOTE3ODgyMDA4OTIAAR5pECY-nCKehltaxi3L0tOhwseWIBPSNuCnhPa1DjeZbv1j-D5WweC7xcGgCQ_aem_50v04K0s824MoJ2jKqip_w&h=AUB0HqFWbW6RQlhu3bYSF6YnVPP795TJYDSauNXKlBSOVlwvU9OAfrVzBOUN1iZWVyQf41jCgsk3nV7UFas3s7TpkjE-AU-ulrJ6mQecsx56OpVLq7zL3qD0pkBHlqfD5X6-Kw)

