# DEVER backup operations knowledge base

Tài liệu vận hành và bằng chứng kiểm tra sau khi chuyển backup/drift scheduler từ Oracle sang máy cá nhân ngày **19/12/2026**. MongoDB Atlas, Cloudflare R2 và các ứng dụng vẫn ở đích triển khai cũ.

## Tài liệu cần đọc

- [Runbook tiếng Việt](wiki/concepts/Backup-Operations.md): cấu hình, kiểm tra hằng ngày, tên backup UTC, xử lý lỗi, bảo trì, giới hạn restore và rollback.
- [Biên bản di dời và tái kiểm tra](wiki/audits/2026-12-19-personal-ops-migration.md): các kiểm tra đã chạy, thời điểm và các bước chưa xác minh.
- [Operations README](ops/cloud-scheduler/README.md): đường dẫn runtime, systemd units và thao tác rollback.
- [Bằng chứng dạng JSON](ops/cloud-scheduler/revalidation-20261219.json).
- [Chỉ mục knowledge base](wiki/index.md).

## Địa chỉ quản trị và dữ liệu riêng

Đây là bản có thể xuất bản lên Git: địa chỉ host và mã instance đã được thay bằng ký hiệu. Trước khi dùng lệnh SSH, đặt `OPS_HOST` và `ORACLE_STANDBY_HOST` theo bàn giao nội bộ; không dùng nguyên placeholder. Tài khoản quản trị hiện tại và SSH key cũng phải khớp quyền được cấp.

Bản nội bộ có inventory thực tế nằm ở `/opt/dever-ops/docs/README.md` trên server đang hoạt động. Credentials nằm riêng tại `/etc/dever-ops/secrets.json`, không nằm trong thư mục docs hoặc Git. Không đưa private SSH key, URI database thật, token, dữ liệu thành viên hoặc file backup vào repository.

## Phạm vi bằng chứng

Backup qua systemd đã thành công và được đọc lại từ R2: **30 collection, 471 bản ghi, 412841 byte**. Drift production và một timer lịch riêng đều thành công. Timer trên máy cũ và các tác vụ Windows đã tắt.

Lần chạy hằng ngày 03:00/03:30 tiếp theo, reboot host, full restore vào MongoDB cô lập và gửi cảnh báo Telegram chưa được xác minh. Bản JSON là bằng chứng tại thời điểm kiểm tra, không phải health check trực tiếp.

Bản xuất bản gồm sáu tài liệu Markdown/JSON đã được kiểm tra liên kết và anchor nội bộ, cú pháp JSON, sáu khối lệnh shell bằng `sh -n`, ký hiệu thay địa chỉ quản trị và đối chiếu để không chứa giá trị secrets thật. Thay đổi trong README backend chỉ thêm liên kết đến bộ tài liệu này; không chạy lại lint/typecheck/build hoặc browser tests của ứng dụng cho thay đổi chỉ có docs.

## Bảo trì tài liệu

Đây là bản xuất bản có chọn lọc từ wiki/ops của workspace WEB_DEVER. Khi đổi host, lịch, runtime hoặc cấu hình, cập nhật runbook, biên bản có ngày và JSON, rồi đồng bộ bản nội bộ trên server. Không thay kết quả đã ghi nhận bằng khẳng định về lần chạy chưa quan sát. Các script restore lịch sử được mô tả để cảnh báo giới hạn; chúng không được đóng gói hoặc chứng nhận trong thay đổi docs này.
