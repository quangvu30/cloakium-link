# Changelog

One release covers the Chrome extension, the agent plugins and Cloakium Link Local.

- [0.8.2](releases/0.8.2.md) (2026-12-08)
- [0.8.1](releases/0.8.1.md) (2026-12-06)
- [0.8.0](releases/0.8.0.md) (2026-12-05)
- [0.7.0](releases/0.7.0.md) (2026-11-27)
- [0.6.0](releases/0.6.0.md) (2026-11-21)
- [0.5.0](releases/0.5.0.md) (2026-11-21)
- [0.4.0](releases/0.4.0.md) (2026-11-17)
- [0.3.5](releases/0.3.5.md) (2026-11-13)
- [0.3.4](releases/0.3.4.md) (2026-11-07)
- [0.3.3](releases/0.3.3.md) (2026-11-07)
- [0.3.2](releases/0.3.2.md) (2026-11-07)
- [0.3.1](releases/0.3.1.md) (2026-11-05)
- [0.3.0](releases/0.3.0.md) (2026-11-05)
- [0.2.2](releases/0.2.2.md) (2026-11-04)
- [0.2.1](releases/0.2.1.md) (2026-11-01)
- [0.2.0](releases/0.2.0.md) (2026-11-01)
- [0.1.1](releases/0.1.1.md) (2026-10-25)
- [0.1.0](releases/0.1.0.md) (2026-10-19)

---

## Cloakium Link 0.8.2 (2026-12-08)

### Tiếng Việt

- Agent qua Cloakium và Agent trên máy: kết quả của tool `screenshot` giờ ghi rõ ảnh đã nằm trong kết quả (trước đây ghi nhầm là chỉ user thấy ảnh, nên agent tưởng mình không có ảnh). Ảnh quá lớn để gửi về thì kết quả cũng nói rõ.
- Agent trong side panel không đổi: ảnh vẫn hiện cho user, kết quả chỉ có thông tin về ảnh.
- Không thêm quyền mới cho extension.

### English

- Agents via Cloakium and Local agents: the `screenshot` tool result now says the image is attached to the result (it used to say only the user sees the image, so agents assumed they had none). When an image is too large to return, the result says so.
- The agent in the side panel is unchanged: the image is shown to the user and the result has metadata only.
- No new extension permissions.

---

## Cloakium Link 0.8.1 (2026-12-06)

### Tiếng Việt

- Đổi tên hai cách cho agent điều khiển Chrome ở tab Từ xa: **Agent qua Cloakium** (trước là "Agent CLI") và **Agent trên máy** (trước là "Agent CLI trên máy này"). Tiếng Anh: **Agents via Cloakium** và **Local agents**. Plugin, thông báo của Chrome và hướng dẫn dùng tên mới.
- Phần cài đặt Agent trên máy (tên profile, cổng, ghép) chỉ hiện khi bật công tắc **Cho phép agent trên máy**.
- Tab Workflows khi chưa có workflow nào: thêm link **Khám phá xem bạn có thể làm gì với Cloakium Link** tới trang giới thiệu.
- Logo Cloakium Link mới cho icon extension và side panel.
- Plugin `cloakium-link`: chỉ cần gói Cloakium Link khi site Cloakium yêu cầu (tool `profiles` sẽ báo).
- Không thêm quyền mới cho extension.

### English

- The two ways for agents to drive Chrome in the Remote tab are renamed: **Agents via Cloakium** (was "CLI agent") and **Local agents** (was "CLI agents on this computer"). The plugins, Chrome notifications and setup guides use the new names.
- The Local agents settings (profile name, port, pairing) show only when **Allow local agents** is on.
- Workflows tab with no workflows yet: a **See what you can do with Cloakium Link** link to the landing page.
- New Cloakium Link logo for the extension icons and the side panel.
- `cloakium-link` plugin: a Cloakium Link plan is needed only when the Cloakium site requires one (the `profiles` tool says so).
- No new extension permissions.

---

## Cloakium Link 0.8.0 (2026-12-05)

### Tiếng Việt

- **Agent CLI trên máy này (Cloakium Link Local)**: agent chạy trên chính máy tính của bạn điều khiển nhiều Chrome profile cùng lúc, không qua server Cloakium, không cần tài khoản hay gói.
- Công tắc riêng ở tab Từ xa cho từng profile, mặc định tắt. Lần đầu Chrome hỏi **Cho phép** kèm mã 6 số; mã khớp với mã agent báo thì bấm. Khoá của profile nằm trong Chrome và không xuất ra được.
- Plugin cho agent chuyển vào repo này (thư mục `plugin/`, marketplace `quangvu30/cloakium-link`); repo `cloakium-link-plugin` ngừng cập nhật. Plugin mới `cloakium-link-local`. Plugin `cloakium-link` đăng nhập bằng OAuth, giấy phép Apache-2.0.
- Mỗi version có release note (`CHANGELOG.md`, `releases/`). Extension, plugin và Cloakium Link Local dùng chung một số version.
- Không thêm quyền mới cho extension.

### English

- **CLI agents on this computer (Cloakium Link Local)**: an agent running on your own computer drives several Chrome profiles at once, with no Cloakium server, account or plan.
- A separate switch per profile in the Remote tab, off by default. The first time, Chrome asks you to **Allow** with a 6-digit code; click it when the code matches the one the agent shows. The profile's key stays in Chrome and cannot be exported.
- The agent plugins moved into this repository (`plugin/` folder, marketplace `quangvu30/cloakium-link`); the `cloakium-link-plugin` repository is no longer updated. New plugin `cloakium-link-local`. The `cloakium-link` plugin signs in with OAuth and is licensed Apache-2.0.
- Every version has release notes (`CHANGELOG.md`, `releases/`). The extension, the plugins and Cloakium Link Local share one version number.
- No new extension permissions.

---

## Cloakium Link 0.7.0 (2026-11-27)

### Tiếng Việt

- **Cloakium AI Models** là provider mặc định: một API key Cloakium cho nhiều model.
- Provider mới: endpoint tương thích Anthropic với base URL tuỳ chọn.
- Chính sách bảo mật: Cloakium AI Models đi qua gateway của Cloakium.

### English

- **Cloakium AI Models** is the default provider: one Cloakium API key for many models.
- New provider: Anthropic-compatible endpoint with your own base URL.
- Privacy policy: Cloakium AI Models goes through Cloakium's gateway.

---

## Cloakium Link 0.6.0 (2026-11-21)

### Tiếng Việt

- **Agent CLI** (Claude Code, Codex, Gemini CLI…) dùng các tool của extension qua MCP trên Cloakium, cần gói Cloakium Link.
- Công tắc "Cho phép agent CLI" riêng cho từng profile Chrome, mặc định tắt; nhãn CLI và banner khi agent làm việc.
- Lệnh cần bạn có mặt (tải file từ máy lên, gọi DevTools trực tiếp, override…) bị từ chối với agent CLI.
- Gồm cả các thay đổi của 0.5.0.

### English

- **CLI agents** (Claude Code, Codex, Gemini CLI…) use the extension's tools through MCP on Cloakium; needs a Cloakium Link plan.
- An "Allow CLI agents" switch per Chrome profile, off by default; CLI badge and banner while an agent works.
- Calls that need you at the browser (uploading a local file, raw DevTools calls, overrides…) are refused for CLI agents.
- Includes the 0.5.0 changes.

---

## Cloakium Link 0.5.0 (2026-11-21)

### Tiếng Việt

- **Overrides**: thay response của trang như Local Overrides của DevTools (URL, status, header, body); công tắc chung "Áp dụng cho mọi trang".
- Tool cho agent: `override_list`, `override_set`, `override_remove`, `override_enable` (thay đổi luôn hỏi bạn trước).
- Làm lại tab Network (tìm kiếm, lọc theo loại, chi tiết Headers / Payload / Response, sao chép cURL) và tab Log.
- Không phát hành riêng: có trong bản 0.6.0.

### English

- **Overrides**: replace a page's responses like DevTools Local Overrides (URL, status, headers, body); one "Apply on all pages" switch.
- Agent tools: `override_list`, `override_set`, `override_remove`, `override_enable` (changes always ask you first).
- Network tab redesign (search, type filters, Headers / Payload / Response detail, copy as cURL) and Log tab redesign.
- Not published on its own: included in 0.6.0.

---

## Cloakium Link 0.4.0 (2026-11-17)

### Tiếng Việt

- Làm lại tab Chat (thanh tiêu đề hội thoại, gợi ý nhanh khi chat trống) và tab Workflow.
- Marketplace ngay trong side panel: 5 workflow phổ biến, thêm bằng một nút khi đã đăng nhập.

### English

- Chat tab redesign (conversation title bar, quick starts on an empty chat) and Workflows tab redesign.
- Marketplace in the side panel: the 5 most popular workflows, one-click Add when signed in.

---

## Cloakium Link 0.3.5 (2026-11-13)

### Tiếng Việt

- Đợt sửa bảo mật từ review 2026-11-12: `wait_for` chỉ nhận selector, `request_detail` giới hạn ở tab đang làm việc, danh sách chặn cho `cdp_call`, nội dung trang luôn là dữ liệu chứ không phải chỉ dẫn, cổng panel chỉ nhận side panel của chính extension.
- Chạy workflow theo tên bằng `@Tên khoá=giá trị` trong chat; Telegram có bàn phím nút `@tên`.
- Tab Từ xa và Cài đặt làm lại dạng thẻ.

### English

- Security fixes from the 2026-11-12 review: `wait_for` takes a selector only, `request_detail` is scoped to the working tab, a denylist for `cdp_call`, page content is always data and never instructions, the panel port only accepts the extension's own side panel.
- Run a workflow by name with `@Name key=value` in the chat; Telegram gets a keyboard of `@name` buttons.
- Remote and Settings tabs rebuilt as cards.

---

## Cloakium Link 0.3.4 (2026-11-07)

### Tiếng Việt

- Tool mới cho trợ lý Hongguo (dùng tài khoản Cloakium đã ghép).

### English

- New tool for the Hongguo helper (uses the paired Cloakium account).

---

## Cloakium Link 0.3.3 (2026-11-07)

### Tiếng Việt

- Dán ảnh (Ctrl+V) vào khung chat, tối đa 4 ảnh mỗi tin.
- Sửa lỗi tin nhắn của bạn bị gửi hai lần trong một lượt.

### English

- Paste images (Ctrl+V) into the chat, up to 4 per message.
- Fix: your message was sent twice in one turn.

---

## Cloakium Link 0.3.2 (2026-11-07)

### Tiếng Việt

- Tối đa 3 workflow trong extension khi chưa đăng nhập.
- Agent chạy tới 200 bước mỗi lượt và 500 000 token.

### English

- At most 3 workflows in the extension when signed out.
- The agent can run up to 200 steps per turn and 500,000 tokens.

---

## Cloakium Link 0.3.1 (2026-11-05)

### Tiếng Việt

- Đồng bộ theo giới hạn workflow của gói Cloakium Link: không đẩy lên bản đã bị khoá, không tạo thêm khi đã hết chỗ.

### English

- Sync follows the Cloakium Link plan's workflow limit: no push to locked copies, no new uploads once the limit is reached.

---

## Cloakium Link 0.3.0 (2026-11-05)

### Tiếng Việt

- **Đăng nhập Cloakium** từ tab Workflow (mở trang web, bấm Cho phép).
- Đồng bộ workflow hai chiều với tài khoản: lưu ở đây thì có trên web, sửa trên web thì về lại đây; xung đột thì bạn chọn bản giữ lại.

### English

- **Sign in to Cloakium** from the Workflows tab (opens the website, click Allow).
- Two-way workflow sync with your account: saved here shows up on the web, edited on the web comes back here; on conflict you pick the copy to keep.

---

## Cloakium Link 0.2.2 (2026-11-04)

### Tiếng Việt

- Câu trả lời trong panel hiện được bảng Markdown và link trần.

### English

- Panel replies render Markdown tables and bare links.

---

## Cloakium Link 0.2.1 (2026-11-01)

### Tiếng Việt

- Nút **Sửa** của workflow mở editor trên web Cloakium (`/flow`).

### English

- A workflow's **Edit** button opens the editor on the Cloakium site (`/flow`).

---

## Cloakium Link 0.2.0 (2026-11-01)

### Tiếng Việt

- **Workflow**: trợ lý tự dựng workflow (danh sách bước cố định) từ việc vừa làm và lưu trong Chrome này.
- Tab Workflow trong side panel: chạy với tham số, dừng, xem từng bước.
- Telegram: `/flows`, `/run <số|tên> khoá=giá trị`, `/allow <số>`.
- Mỗi workflow xin quyền một lần trước lần chạy đầu tiên.

### English

- **Workflows**: the assistant builds a workflow (a fixed list of steps) from what it just did and saves it in this Chrome.
- Workflows tab in the side panel: run with inputs, stop, see each step.
- Telegram: `/flows`, `/run <n|name> key=value`, `/allow <n>`.
- Each workflow asks for its permissions once, before its first run.

---

## Cloakium Link 0.1.1 (2026-10-25)

### Tiếng Việt

- Câu hỏi nối tiếp giữ được kết quả tool của lượt trước: trợ lý không còn quên những gì vừa đọc trên trang.

### English

- Follow-up questions keep the previous turn's tool results: the assistant no longer forgets what it just read on the page.

---

## Cloakium Link 0.1.0 (2026-10-19)

### Tiếng Việt

- Bản đầu tiên. Trợ lý AI trong side panel đọc và thao tác trang đang mở, dùng API key của bạn (Anthropic, OpenAI, endpoint tương thích).
- Điều khiển Chrome từ xa qua mục **Chrome của tôi** trên Cloakium: hình và thao tác đi thẳng giữa hai trình duyệt (WebRTC), mỗi lần kết nối cần mật khẩu truy cập.
- Bot Telegram của riêng bạn: giao việc, xem ảnh chụp màn hình, chuyển tab, mở địa chỉ. Chỉ các Telegram ID bạn cho phép mới ra lệnh được.
- Tín hiệu luôn hiện khi Chrome đang bị điều khiển: nhãn LIVE, thông báo, nút Ngắt.

### English

- First release. An AI assistant in the side panel reads and acts on the open page with your own API key (Anthropic, OpenAI, compatible endpoints).
- Remote control from **My Chrome** on Cloakium: picture and input go straight between the two browsers (WebRTC); every connection needs your access password.
- Your own Telegram bot: give tasks, get screenshots, switch tabs, open addresses. Only the Telegram IDs you allow can send commands.
- Always-on signals while Chrome is controlled: LIVE badge, notifications, Disconnect button.
