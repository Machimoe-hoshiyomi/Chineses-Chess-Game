# Cờ Tướng · Chinese Chess Game

**Caeloria Studio** · Đồ án Quản lý dự án công nghệ thông tin

Game cờ tướng 2D dành cho hai người chơi trên cùng một máy Windows. Nhóm phát triển bằng Unity 6 và C#. Bản mẫu đầu tiên tập trung vào cách đi Xe ở thế khai cuộc. Nhóm sẽ kiểm tra cả nước đi hợp lệ, nước bị từ chối và thao tác đặt lại ván.

> **Trạng thái · Đang thiết lập dự án (CCG-73)**
>
> Nhánh `main` hiện chỉ có tài liệu. Nhóm chưa đưa dự án Unity, scene khởi động hoặc bản chạy Windows lên nhánh này. Các bước chạy và kiểm thử bên dưới áp dụng khi có mã nguồn.

## Phạm vi bản PvP

- Khởi tạo 32 quân trên 90 giao điểm. Đỏ đi trước, hai bên luân phiên chọn quân và điểm đến.
- Kiểm tra nước đi và ăn quân của Tướng, Sĩ, Tượng, Mã, Xe, Pháo và Tốt. Từ chối nước đi khiến Tướng bên mình bị chiếu hoặc khiến hai Tướng đối mặt.
- Hiển thị lượt, quân đã mất và cảnh báo chiếu. Cho phép tạm dừng, tiếp tục, chơi lại hoặc về menu.
- Khóa bàn khi ván kết thúc. Theo quy ước của bản này, bên hết nước hợp lệ thua kể cả khi không bị chiếu. Ván hòa khi cùng một thế cờ với cùng bên tới lượt xuất hiện lần thứ ba.

Chơi với máy, hoàn tác và lưu ván thuộc phần mở rộng.

## Mở dự án trên Windows

### 1. Lấy mã nguồn

Cài Git và Unity Hub. Mở PowerShell tại thư mục muốn lưu mã nguồn rồi chạy các lệnh sau.

```powershell
git clone https://github.com/Machimoe-hoshiyomi/Chineses-Chess-Game.git
cd Chineses-Chess-Game
git rev-parse --short HEAD
```

Lệnh cuối in mã commit hiện tại. Nếu đã có bản clone, dùng `git pull --ff-only` trên nhánh `main` trước khi lấy mã commit để kiểm thử.

### 2. Chọn đúng Unity Editor và scene

Khi nhóm đã đưa dự án lên GitHub, chạy lệnh sau trong thư mục repo để tìm tệp phiên bản và các scene đã được commit.

```powershell
git ls-files -- "*ProjectSettings/ProjectVersion.txt" "*.unity"
```

1. Tìm thư mục chứa đồng thời `Assets/`, `Packages/` và `ProjectSettings/`. Nếu chưa có `ProjectVersion.txt`, kiểm tra lại nhánh và commit được bàn giao.
2. Đọc giá trị `m_EditorVersion` trong `ProjectSettings/ProjectVersion.txt` và cài đúng bản Unity Editor đó qua Hub.
3. Trong [Unity Hub](https://docs.unity.com/en-us/hub/project-manage), chọn **Projects → Add → Add project from disk** và trỏ tới thư mục dự án.
4. Mở dự án, đợi Unity nạp tài nguyên và biên dịch. Trong cửa sổ **Project**, mở tệp `.unity` khởi động được chỉ định cho bản kiểm thử rồi nhấn **Play**.

## Kiểm tra bản mẫu đầu tiên

Dùng cùng một commit cho các bước bên dưới. Nhìn từ phía Đỏ, các cột chạy từ `a` đến `i` từ trái sang phải. Hàng `0` ở phía Đen, hàng `9` ở phía Đỏ. **Đặt lại bàn trước mỗi lần thử nước Xe** để giữ nguyên điều kiện ban đầu.

| Ca | Thao tác | Kết quả mong đợi |
| --- | --- | --- |
| TC01 · Khai cuộc | Mở ván mới hai lần | Mỗi lần có 16 quân mỗi bên. Hai Xe Đỏ ở `a9` và `i9`. Đỏ đi trước. |
| TC02 · Đi thẳng | Chọn Xe Đỏ ở `a9`, đi tới `a8` | Xe tới `a8` đúng một lần, `a9` trống và lượt chuyển sang Đen. |
| TC03 · Đi chéo | Thử `a9 → b8` | Xe vẫn ở `a9`, bàn cờ và lượt Đỏ giữ nguyên. |
| TC03 · Bị cản | Thử `a9 → a5` qua Tốt Đỏ ở `a6` | Xe không vượt qua Tốt. Vị trí hai quân và lượt Đỏ giữ nguyên. |
| TC01 · Đặt lại | Đi một nước hợp lệ rồi đặt lại ván | Khôi phục đủ 32 quân ở thế khai cuộc, xóa trạng thái ván trước và trả lượt cho Đỏ. |

**Kiểm thử tự động.** Khi có bộ kiểm thử [Unity Test Framework](https://docs.unity.com/en-us/engine/6000.7/manual/programming-environment/test-framework-introduction/running-tests/workflow-run-test), mở **Window → General → Test Runner**, chọn **EditMode** để kiểm tra dữ liệu và luật, **PlayMode** để kiểm tra tương tác trong scene. Chọn **Run All** cho từng nhóm. Ghi lại số ca đã chạy và các lỗi trong Console.

**Bàn giao cho QA.** Ghi mã commit, phiên bản Editor, đường dẫn scene và kết quả thực tế của từng ca. Đính kèm ảnh hoặc log ở CCG-75. Nếu có lỗi, ghi rõ thế cờ, bên tới lượt và nước đi để người khác có thể tái hiện.

## Kiến trúc dự kiến

```mermaid
flowchart TD
    UI["Giao diện Unity"] -->|Chọn quân và đích| Game["Điều phối ván"]
    Game -->|Yêu cầu kiểm tra| Rules["Luật cờ"]
    Rules -->|Đọc vị trí và lượt| State["Trạng thái ván trong bộ nhớ"]
    State --> Board["Bàn cờ 9 × 10 và các quân"]
    Rules -->|Hợp lệ hoặc lý do từ chối| Game
    Game -->|Chỉ cập nhật khi hợp lệ| State
    Game -->|Hiển thị kết quả| UI
```

Lớp luật kiểm tra nước đi trên trạng thái hiện tại. Nếu nước đi sai, giao diện hiển thị lý do và giữ nguyên bàn cờ. Nếu hợp lệ, bộ điều phối cập nhật vị trí, quân bị ăn, lượt và kết quả ván trước khi làm mới giao diện.

| Thư mục dự kiến | Nội dung |
| --- | --- |
| `Assets/Scenes/` | Scene khởi động và bàn chơi |
| `Assets/Scripts/Core/` | Tọa độ, phe, loại quân và dữ liệu bàn cờ |
| `Assets/Scripts/Rules/` | Nước đi, chiếu và điều kiện kết thúc |
| `Assets/Scripts/Game/` | Quản lý lượt và vòng đời ván |
| `Assets/Scripts/UI/` | Xử lý thao tác, hiển thị bàn cờ và menu |
| `Assets/Tests/` | Kiểm thử Edit Mode và Play Mode |

## Phối hợp qua Git và Jira

Đưa `Assets/` cùng các tệp `.meta`, `Packages/` và `ProjectSettings/` vào Git. Trước lần commit Unity đầu tiên, kiểm tra `.gitignore` để loại các thư mục sinh tự động như `Library/`, `Temp/`, `Logs/` và `obj/`.

| Mã Jira | Phần bàn giao |
| --- | --- |
| CCG-73 | Cấu hình dự án, phiên bản Editor, scene khởi động và hướng dẫn chạy |
| CCG-14, CCG-15, CCG-18 | Dữ liệu bàn cờ, thế khai cuộc và luật Xe, Pháo |
| CCG-74 | Bản mẫu tương tác để chọn Xe, đi quân và đặt lại bàn |
| CCG-75 | Kết quả kiểm tra bản mẫu trên Windows |
