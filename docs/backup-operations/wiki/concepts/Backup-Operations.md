# Vận hành backup và kiểm tra triển khai DEVER

Tài liệu vận hành hiện tại sau lần chuyển Oracle → máy cá nhân ngày 19/12/2026. Đọc [biên bản di dời](../audits/2026-12-19-personal-ops-migration.md) để xem bằng chứng, thời điểm kiểm tra và các giới hạn. Thông tin dưới đây mô tả scheduler; database và kho lưu trữ vẫn ở dịch vụ cloud cũ.

## 1. Sơ đồ và cấu hình đang dùng

```mermaid
flowchart LR
    T[systemd timer trên máy cá nhân] --> B[backup: 03:30 Việt Nam]
    T --> D[drift: 03:00 Việt Nam]
    A[(MongoDB Atlas)] -->|đọc từng collection| B
    B -->|JSON và kiểm tra HEAD| R[(Cloudflare R2)]
    D --> G[GitHub và Railway]
    B -->|khi lỗi| N[Telegram đã cấu hình]
    D -->|khi lỗi hoặc lệch phiên bản| N
```

| Thành phần | Cấu hình |
| --- | --- |
| Máy đang hoạt động | `${OPS_HOST}`, Ubuntu 22.04.5 LTS, x86_64 |
| Truy cập quản trị | `ssh -i ~/.ssh/id_ed25519 root@${OPS_HOST}`, cổng 22; private key ở máy người quản trị |
| Tài khoản chạy tác vụ | `deverops`, không phải root; không có shell đăng nhập |
| Node.js | 22.22.1, `/usr/bin/node` trỏ tới `/usr/local/lib/nodejs/node-v22.22.1-linux-x64/bin/node` |
| Chương trình | `/opt/dever-ops/jobs.cjs`, `package.json`, `package-lock.json`, `node_modules/` |
| Cấu hình bí mật | `/etc/dever-ops/secrets.json`, `root:deverops`, `0640`; thư mục cha `0750` |
| Giới hạn mỗi service | 650 MiB RAM, timeout 20 phút; chưa đo đỉnh RAM thực tế |
| Timer | `dever-drift.timer` 03:00; `dever-backup.timer` 03:30; `Asia/Ho_Chi_Minh`, `Persistent=true` |
| Oracle cũ | VM và boot disk 50 GB đã được xác nhận `TERMINATED` lúc 13:58:29 UTC ngày 19/12/2026; không còn máy dự phòng rollback |

Máy được kiểm tra có 1 CPU logic, khoảng 23,4 GiB RAM và 76 GB đĩa trống. Đây là cấu hình toàn máy lúc kiểm tra, không phải tài nguyên đã dành riêng cho DEVER. Backup tải trọn từng collection vào RAM trước khi gửi; cần đo lại khi collection lớn lên. Đĩa không chứa toàn bộ lịch sử backup R2.

## 2. Kiểm tra hằng ngày — chỉ đọc

Chạy trên máy đang hoạt động:

```sh
date -Is
timedatectl show -p NTPSynchronized -p Timezone
sudo systemctl is-enabled dever-drift.timer dever-backup.timer
sudo systemctl is-active dever-drift.timer dever-backup.timer
sudo systemctl list-timers 'dever-*' --all --no-pager
sudo journalctl -u dever-backup.service -u dever-drift.service \
  --since '2 days ago' --no-pager -o short-iso
```

Cần thấy timer `enabled`, `active`; log của lần chạy mong đợi có `BACKUP_OK` hoặc `DRIFT_WATCH_OK` cùng dòng systemd `Finished`. `JOB_FAILED`, `Failed`, timeout hoặc OOM cần được xử lý. Service loại `oneshot` thường `inactive` sau khi hoàn thành; điều đó không có nghĩa timer bị tắt.

Không dùng riêng `Result=success` hoặc `ExecMainStatus=0` để chứng minh một lần chạy: systemd có thể thu hồi trạng thái service khi không còn hoạt động. Tương tự, cột `LAST` của timer không tự chứng minh backup thành công; dấu thời gian timer từng được khởi tạo thủ công trong lúc chuyển máy. Đối chiếu journal và file R2 của đúng lần chạy.

Server dùng UTC, còn lịch timer ghi rõ múi giờ Việt Nam. Log `20:30 UTC` tương ứng `03:30` Việt Nam ngày tiếp theo. Ví dụ lần backup 03:30 sáng **20/12 Việt Nam** dùng prefix **`backups/2026-12-19/`**, vì code đặt tên theo ngày UTC.

## 3. Chạy lại và kiểm tra không gửi cảnh báo

Lệnh dưới đây chạy drift chỉ đọc, dùng đúng tài khoản dịch vụ và không gửi Telegram:

```sh
cd /opt/dever-ops
sudo -u deverops /usr/bin/node /opt/dever-ops/jobs.cjs drift --no-alerts
```

Chạy lại backup thực tế sẽ đọc Atlas và ghi vào bucket R2 đang cấu hình. Nó có thể **ghi đè các file cùng ngày UTC**; không có `dry-run`. `--no-alerts` chỉ tắt thông báo, không ngăn ghi dữ liệu. Chỉ chạy lại khi đã chấp nhận việc ghi đè và không có backup khác đang chạy:

```sh
sudo systemctl is-active dever-backup.service
# Nếu active/activating, đợi tác vụ kết thúc; không chạy thêm bản thứ hai.
sudo systemctl start dever-backup.service
sudo journalctl -u dever-backup.service --since '10 minutes ago' --no-pager
```

Lệnh `systemctl start` dùng cấu hình cảnh báo bình thường. Không thể thêm `--no-alerts` vào lệnh `systemctl` để truyền nó cho Node.js. Kiểm thử có ghi dữ liệu nên dùng prefix riêng và chỉ quản trị viên đã đọc code mới thực hiện; xem biên bản di dời về lần thử đã làm.

## 4. Sau mất điện, khởi động lại hoặc mất mạng

- Máy phải được bật và có Internet. `Persistent=true` cho phép chạy bù lịch bị bỏ lỡ khi timer hoạt động trở lại; không đảm bảo backup thành công nếu mạng/cloud chưa sẵn sàng.
- Hai service có thể chạy gần nhau lúc chạy bù; cần kiểm tra cả hai log. Không có cơ chế tự retry theo vòng lặp. Lỗi trong một lần chạy không được hiểu là sẽ tự thử lại ngay.
- Sau khi máy trở lại, dùng các lệnh kiểm tra ở mục 2. Nếu cần thử lại, dùng mục 3 và tránh trùng tác vụ.
- Không reboot máy dùng chung chỉ để thử backup; thống nhất thời gian với người quản lý máy trước.

## 5. Xử lý sự cố

| Dấu hiệu | Kiểm tra / xử lý |
| --- | --- |
| SSH không vào được | Kiểm tra IP, port, VPN/firewall, tài khoản và public key; không bật đăng nhập root bằng mật khẩu chỉ để chữa lỗi key |
| Timer disabled/inactive | Xác nhận đây là máy chính duy nhất, rồi `sudo systemctl enable --now dever-drift.timer dever-backup.timer` |
| Thiếu `BACKUP_OK` | Xem journal đúng ngày, trạng thái mạng, DNS và quyền đọc cấu hình; log chương trình cố ý không in URI/token |
| Không kết nối Atlas | Kiểm tra DNS/TLS, Atlas Network Access cho IP egress hiện tại và thông tin kết nối; không mở rộng mạng theo kiểu cho phép mọi IP để thử |
| R2 trả lỗi | Kiểm tra endpoint, bucket và quyền token với bucket/prefix; không in access key/secret khi chẩn đoán |
| `UNKNOWN` hoặc `STALE` trong drift | Kiểm tra GitHub token, Railway token và dashboard triển khai; drift hiện không tự redeploy và không kiểm tra đầy đủ sức khỏe runtime Vercel |
| Timeout hoặc OOM | Đọc journal, kích thước collection và giới hạn `MemoryMax`; không tăng giới hạn hoặc retry nhiều bản cùng lúc khi chưa tìm nguyên nhân |
| Không có Telegram | Chương trình chỉ gửi trong nhánh lỗi/drift; thành công không gửi. Kiểm tra cấu hình có mặt mà không in giá trị. Chưa kiểm thử gửi cảnh báo sau di dời |
| Có file nhưng không chắc khôi phục được | HEAD chỉ so độ dài. Cần GET/parse, kiểm tra tính đầy đủ và thử restore vào MongoDB cô lập trước khi công bố khả năng phục hồi |

File backup có dữ liệu thành viên và thông tin xác thực đã băm: không mở quyền công khai, không đưa lên Git, ticket hoặc chat. Không sao chép nguyên nội dung journal chưa kiểm tra vào báo cáo.

## 6. Bí mật và bảo trì

Các tên cấu hình cần có: `DB_URI`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `GITHUB_TOKEN`, `RAILWAY_TOKEN`, cùng `R2_ENDPOINT` hoặc `R2_ACCOUNT_ID`. `R2_BUCKET_NAME` có mặc định trong code. Cảnh báo dùng `DEVER_ALERT_BOT_TOKEN` và `DEVER_ALERT_CHAT_ID`.

Chỉ chuyển cấu hình qua kênh mã hóa. Giữ một bản khôi phục bí mật ở nơi riêng do chủ hệ thống quản lý; thư mục docs không phải nơi backup credentials. Sau khi thay cấu hình:

```sh
sudo chown root:deverops /etc/dever-ops/secrets.json
sudo chmod 0640 /etc/dever-ops/secrets.json
sudo chmod 0750 /etc/dever-ops
sudo -u deverops test -r /etc/dever-ops/secrets.json
```

Service đọc JSON lúc bắt đầu mỗi lần chạy. Thay file service/timer mới cần `sudo systemctl daemon-reload`; thay timer còn cần khởi động lại timer đó và kiểm tra lịch tiếp theo. Ghi lại thay đổi và chỉ có một máy chạy lịch.

Để cài lại dependencies bằng lockfile trên máy hiện tại, npm đi kèm Node nằm tại `/usr/local/lib/nodejs/node-v22.22.1-linux-x64/bin/npm`; chưa tạo lệnh `npm` toàn cục. Trước bảo trì phải tắt timer và đợi tác vụ đang chạy kết thúc; sao lưu source/lockfile, rồi dùng `npm ci --omit=dev --no-audit --no-fund` từ thư mục ứng dụng bằng đường dẫn npm đầy đủ. Đọc lifecycle scripts trước khi chạy. Đây là hướng dẫn bảo trì, chưa thực hiện cài lại trong đợt kiểm tra tài liệu.

`install.sh` lịch sử cần Node/npm có sẵn, chạy `npm install` và tạo lại unit; nó không tự cài Node, chuyển secrets hoặc bật timer. Không chạy lại như một lệnh sửa lỗi chung. Khi dựng máy thay thế, dùng source/lockfile đã kiểm chứng, tài khoản/quyền thư mục như mục 1; kiểm tra với `--no-alerts` và prefix thử riêng trước khi chuyển lịch.

## 7. Khôi phục dữ liệu và giới hạn

Backup hiện tại là JSON từng collection, không phải snapshot giao dịch hoặc `mongodump`; không sao lưu đầy đủ indexes, validators và mọi BSON type. Không có manifest kết thúc cho một lần chạy nên một prefix bị chạy lỗi có thể chứa file mới/cũ trộn nhau. RPO mục tiêu khoảng 24 giờ chỉ đạt khi các lần chạy hằng ngày thành công; thời gian phục hồi chưa được đo.

Quy trình restore cần một MongoDB **cô lập hoàn toàn**, dùng credentials và tên database riêng; xác nhận đích trước khi nhập. Tải backup bằng quyền giới hạn, xác minh file/count/schema, nhập dữ liệu rồi kiểm tra counts, BSON types, quan hệ tham chiếu, indexes và hành vi ứng dụng. Không trỏ công cụ restore vào `DB_URI` production.

Hai script lịch sử `ops-restore-insert.js`/`ops-restore-verify.js` ở workspace chưa được chứng nhận trong lần di dời này. Script insert xóa các collection đang có tại đích, chuyển BSON theo heuristic và bỏ qua việc tạo collection rỗng; script verify có spot check không làm tiến trình thất bại trong mọi trường hợp. Cần đọc và gia cố trước khi dùng; không coi tên `RESTORE_OK` là bằng chứng phục hồi đầy đủ.

Sau di dời đã kiểm tra GET/JSON/byte equality trên bản thử và GET/JSON trên bản chính thức. Chưa thực hiện restore MongoDB đầy đủ, reboot host hoặc quan sát lịch 03:00/03:30 tiếp theo. Những giới hạn này phải được giữ trong bàn giao, không đổi thành cam kết “không thể có lỗi”.

## 8. Phục hồi hoặc di dời lần sau

Sau quyết định xóa Oracle ngày 19/12/2026, không còn phương án bật lại máy Oracle cũ. Muốn thay máy chính phải dựng một máy mới; duy trì bản khôi phục credentials riêng, không chỉ dựa vào cấu hình trên máy đang hoạt động. Lịch sử backup vẫn ở R2, không nằm trên boot disk Oracle.

Sau khi xóa Oracle, server mới vẫn truy cập được 1.791 object thuộc 61 ngày backup trên R2; bản mới nhất được đọc lại đủ 30 collection, 471 bản ghi, 412841 byte. Đây là kết quả tại thời điểm kiểm tra, không phải xác nhận đã restore toàn bộ lịch sử. Log systemd cũ được lưu riêng tại `/var/log/dever-migration/oracle-scheduler-journal-20261219.log`, quyền `root:deverops 0640`. Xem [biên bản xóa Oracle](../audits/2026-12-19-oracle-decommission.md).

1. Chuẩn bị máy đích và kiểm tra kết nối, user, runtime, source, quyền secrets, lịch và backup thử riêng.
2. Tắt timer trên máy đang hoạt động; **đợi cả backup và drift kết thúc**. Tắt timer không tự dừng service đang chạy.
3. Chạy acceptance trên máy đích, đọc lại R2 và kiểm tra log.
4. Chỉ bật timer máy đích sau khi kiểm tra thành công; xác nhận timer máy cũ vẫn disabled/inactive.
5. Khi máy chính lỗi, dùng [quy trình phục hồi sau khi bỏ Oracle](../../ops/cloud-scheduler/README.md#recovery-after-oracle-decommission). Nếu máy chính không truy cập được, bảo đảm nó không thể tự quay lại chạy lịch cùng máy thay thế.
6. Giữ máy cũ trong thời gian xác minh; chỉ xóa máy/ổ đĩa khi chủ hệ thống cho phép riêng. Cập nhật inventory, biên bản kiểm tra và bản docs trên server.

## 9. Điểm đọc tài liệu

- Knowledge base: [wiki index](../index.md).
- Vận hành: tài liệu này và [operations README](../../ops/cloud-scheduler/README.md).
- Bằng chứng có ngày tháng: [migration audit](../audits/2026-12-19-personal-ops-migration.md).
- Bản Git thay địa chỉ quản trị bằng ký hiệu; lấy inventory thực tế từ bàn giao nội bộ. Không xuất bản secrets hoặc dữ liệu backup.
