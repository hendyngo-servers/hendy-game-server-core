# Legacy SQL schema inventory

Nguồn được đọc trực tiếp từ file `hendy` trên nhánh `main`. Chỉ thống kê cấu trúc; không chứa dữ liệu dòng, thông tin tài khoản hay giá trị giao dịch.

- Số bảng `CREATE TABLE`: **53**
- Bảng có khóa chính được khai báo: **48**
- Bảng không có khóa chính khai báo: **5**
- Khóa ngoại khai báo: **11**
- Chỉ mục phụ khai báo: **16**
- Bảng có ít nhất một câu lệnh `INSERT`: **38**
- Bảng không có câu lệnh `INSERT` trong dump: **15**

> "Không có INSERT" chỉ mô tả bản dump, không có nghĩa bảng không được ứng dụng sử dụng. Những bảng không có khóa chính cần chiến lược định danh/import riêng; không tự tạo uniqueness trước khi kiểm tra trùng lặp.

| Bảng cũ | Số cột | Khóa chính | Chỉ mục phụ | Có INSERT |
|---|---:|---|---|---|
| `account` | 22 | `id` | `username(username)` | Có |
| `achievement` | 5 | `id` | — | Có |
| `admin_follow` | 7 | — | — | Có |
| `baiviet_hoangvietdung` | 8 | `id` | — | Có |
| `bg_item_template` | 5 | `id` | — | Có |
| `caption` | 2 | `id` | — | Có |
| `card` | 4 | `card_id` | — | Có |
| `card_detail` | 4 | `card_detail_id` | `card_id(card_id)` | Có |
| `clan_sv1` | 11 | `id` | — | Không |
| `clan_sv2` | 10 | `id` | — | Không |
| `cmt_hoangvietdung` | 5 | `id` | — | Không |
| `comment` | 4 | `comment_id` | `question_id(question_id)` | Không |
| `dhvt_template` | 7 | `id` | — | Có |
| `flag_bag` | 6 | `id` | — | Có |
| `gidtcode_history` | 4 | `id` | — | Không |
| `giftcodeviet` | 4 | `id` | — | Có |
| `head_avatar` | 2 | `head_id` | — | Có |
| `history_event` | 4 | `id` | — | Không |
| `history_gold` | 3 | `id` | — | Có |
| `history_receive_goldbar` | 7 | — | `player_id(player_id)` | Không |
| `history_transaction` | 9 | — | — | Không |
| `img_by_name` | 3 | `id` | `NAME(NAME)` | Có |
| `intrinsic` | 8 | `id` | — | Có |
| `items_web` | 5 | `id` | — | Có |
| `item_option_template` | 2 | `id` | — | Có |
| `item_shop` | 10 | `id` | `tab_id(tab_id)`, `temp_id(temp_id)` | Có |
| `item_shop_option` | 3 | — | `item_shop_id(item_shop_id)`, `option_id(option_id)` | Có |
| `item_template` | 14 | `id` | — | Có |
| `map_template` | 13 | `id` | — | Có |
| `mb_bank` | 7 | `id` | — | Không |
| `mob_template` | 9 | `id` | — | Có |
| `naptien` | 11 | `id` | — | Không |
| `nclass` | 2 | `id` | — | Có |
| `npc_template` | 6 | `id` | — | Có |
| `part` | 3 | `id` | — | Có |
| `player` | 50 | `id` | `account_id(account_id)` | Có |
| `post_question` | 6 | `question_id` | `FKpijp3eahwssnf3qu27bydj928(account_id)` | Không |
| `radar` | 13 | `id` | — | Có |
| `recharge_card` | 8 | `recharge_card_id` | `card_detail_id(card_detail_id)`, `account_id(account_id)` | Không |
| `setting` | 6 | `id` | — | Có |
| `shop` | 4 | `id` | `npc_id(npc_id)` | Có |
| `shops_web` | 4 | `id` | — | Không |
| `shop_ky_gui` | 11 | `id` | — | Không |
| `side_task_template` | 7 | `id` | — | Có |
| `skill_template` | 10 | `nclass_id,id` | — | Có |
| `small_version` | 5 | `id` | — | Có |
| `tab_shop` | 3 | `id` | `shop_id(shop_id)` | Có |
| `task_main_template` | 3 | `id` | — | Có |
| `task_sub_template` | 6 | — | `task_main_id(task_main_id)` | Có |
| `trans_log` | 9 | `id` | — | Không |
| `type_item` | 2 | `id` | — | Có |
| `type_map` | 2 | `id` | — | Có |
| `type_sell_item_shop` | 2 | `id` | — | Có |

## Bảng cần chú ý về định danh

Các bảng sau không có khóa chính khai báo trong dump:
- `admin_follow`
- `history_receive_goldbar`
- `history_transaction`
- `item_shop_option`
- `task_sub_template`

Với các bảng này, migration cần tạo khóa surrogate ở schema đích và giữ nguồn định danh (source row locator/hash). Chỉ thêm unique/composite key sau khi chạy duplicate scan.

## Cấu trúc và tương thích

- Dump được tạo bởi phpMyAdmin 5.2.1 trên MariaDB 10.4.32.
- Các bảng dùng InnoDB.
- Dump khai báo nhiều charset/collation; phải chuẩn hóa theo policy utf8mb4 của database đích.
- Hàm SQL `SPLIT_STR` tồn tại trong dump; chỉ viết lại nếu runtime mới còn phụ thuộc.
- Dump khai báo `DEFINER=root@localhost`; không triển khai quyền DEFINER root trên môi trường mới. Đánh giá lại chức năng, quyền SQL và thay bằng routine dưới principal tối thiểu nếu thật sự cần.
