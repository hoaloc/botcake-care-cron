# botcake-care-cron

Lịch tự động gọi kiểm tra "nhắc lại khi khách không trả lời" cho botcake-ai.com mỗi 5 phút.

- Workflow `.github/workflows/care-followup.yml` chạy theo lịch cron `*/5 * * * *` (GitHub Actions, miễn phí vì repo public).
- Workflow KHÔNG chứa secret: mỗi lần chạy nó xin GitHub cấp 1 OIDC token (chỉ workflow này xin được) rồi gửi làm Bearer tới `https://botcake-ai.com/api/cron/care-followup`.
- Web kiểm chứng token (chữ ký + repo + workflow) rồi mới chạy kiểm tra — xem `src/lib/githubOidc.ts` trong code web.
- Lịch 15 phút của Vercel Schedules vẫn chạy dự phòng; nút "Chạy kiểm tra ngay" trong trang Tự động hóa vẫn dùng được.
- Tắt lịch: vào repo này → Actions → chọn workflow → Disable workflow.


Trang thai 2026-12-02 11:15: dang cho GitHub nhan lich chay tu dong lan dau.
