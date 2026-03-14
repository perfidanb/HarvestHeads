# HarvestHeads Plugin

## Giới thiệu

HarvestHeads là một plugin Minecraft cho phép tự động spawn các head (đầu người chơi) trong một vùng được chỉ định trên server. Người chơi có thể thu hoạch (harvest) các head này để nhận phần thưởng. Plugin được thiết kế để hoạt động đồng bộ, tránh tình trạng tràn head khi server tắt và khởi động lại.

## Tính năng chính

- Tự động spawn head trong vùng cấu hình
- Hỗ trợ hologram hiển thị vị trí head
- Hệ thống phần thưởng linh hoạt (item hoặc command)
- Lệnh quản lý head và vùng
- Đồng bộ hóa khi server tắt/khởi động

## Yêu cầu

- Minecraft server (Bukkit/Spigot/Paper) phiên bản 1.16+
- Java 8+
- Plugin DecentHolograms (cho hologram)

## Cài đặt

1. Tải file JAR của plugin từ releases.
2. Sao chép file JAR vào thư mục `plugins/` của server.
3. Khởi động server để tạo file config.yml tự động.
4. Dừng server và chỉnh sửa config.yml theo hướng dẫn bên dưới.
5. Khởi động lại server.

## Cấu hình (config.yml)

File config.yml nằm trong thư mục `plugins/HarvestHeads/`.

### Ví dụ cấu hình cơ bản:

```yaml
# Vùng spawn head
region:
  world: "world"  # Tên thế giới
  x1: -100        # Tọa độ X tối thiểu
  x2: 100         # Tọa độ X tối đa
  y1: 60          # Tọa độ Y tối thiểu
  y2: 80          # Tọa độ Y tối đa
  z1: -100        # Tọa độ Z tối thiểu
  z2: 100         # Tọa độ Z tối đa

# Cài đặt spawn
spawn-interval: 60      # Khoảng thời gian spawn (giây)
max-head: 5             # Số lượng head tối đa
spawn-material: "PLAYER_HEAD"  # Loại block spawn (PLAYER_HEAD hoặc SKULL)
head-texture: ""        # Base64 texture cho head (để trống nếu không dùng)

# Hologram
hologram-lines:
  - "§eHead tại: %x%, %y%, %z%"
  - "§aClick để thu hoạch!"

# Phần thưởng khi harvest
harvest:
  reward-type: "item"   # "item" hoặc "command"
  reward-item: "EMERALD"  # Item reward (nếu reward-type là "item")
  reward-command: "give %player% emerald 1"  # Command reward (nếu reward-type là "command")
  reward-commands:      # Danh sách commands với tỉ lệ
    - command: "give %player% diamond 1"
      chance: 0.1       # 10% tỉ lệ
    - command: "give %player% emerald 5"
      chance: 0.5       # 50% tỉ lệ

# Các loại liềm (liem) để harvest
liems:
  wooden_hoe:
    material: "WOODEN_HOE"
    name: "§aLiềm gỗ"
    lore:
      - "§7Dùng để thu hoạch head"
    harvest-time: 5     # Thời gian thu hoạch (giây)
  stone_hoe:
    material: "STONE_HOE"
    name: "§bLiềm đá"
    lore:
      - "§7Thu hoạch nhanh hơn"
    harvest-time: 3

# Tự động chạy khi server khởi động
auto-run: true
```

### Giải thích chi tiết:

- **region**: Xác định vùng spawn head. Head sẽ spawn ngẫu nhiên trong vùng này.
- **spawn-interval**: Mỗi bao nhiêu giây spawn một head mới.
- **max-head**: Số lượng head tối đa trong vùng cùng lúc.
- **spawn-material**: Loại block dùng để spawn head. Thường là PLAYER_HEAD.
- **head-texture**: Base64 string của texture cho head. Để trống để dùng head mặc định.
- **hologram-lines**: Các dòng text hiển thị trên hologram. Sử dụng %x%, %y%, %z% để hiển thị tọa độ.
- **harvest**: Cấu hình phần thưởng khi thu hoạch head.
  - reward-type: "item" (cho item) hoặc "command" (cho command).
  - reward-commands: Danh sách commands với tỉ lệ xuất hiện.
- **liems**: Các loại công cụ dùng để thu hoạch. Mỗi loại có thời gian thu hoạch khác nhau.
- **auto-run**: Có tự động bắt đầu spawn khi server khởi động hay không.

## Lệnh

### Lệnh cơ bản:

- `/getliem <tên_liem>`: Nhận một liềm cụ thể (ví dụ: `/getliem wooden_hoe`)
- `/giveliem <player> <tên_liem>`: Cho player khác một liềm
- `/hvh start`: Bắt đầu spawn head
- `/hvh stop`: Dừng spawn head
- `/hvh clear`: Xóa tất cả head hiện tại
- `/hvh reload`: Reload config

### Lệnh thiết lập vùng:
- `/hvh setrg`: Lấy item set region
- `/hvh setregion pos1`: Đặt vị trí 1 của vùng (đứng tại vị trí và gõ lệnh)
- `/hvh setregion pos2`: Đặt vị trí 2 của vùng
- `/hvh setregion show`: Hiển thị vùng hiện tại

## Cách sử dụng

1. **Thiết lập vùng**: Sử dụng `/hvh setrg` để xác định vùng spawn.
2. **Cấu hình**: Chỉnh sửa config.yml theo ý muốn.
3. **Bắt đầu**: Gõ `/hvh start` hoặc để auto-run tự động.
4. **Thu hoạch**: Người chơi dùng liềm (nhận từ `/getliem`) để click vào head. Sau thời gian thu hoạch, nhận phần thưởng.

## Lưu ý quan trọng

- Plugin sẽ tự động xóa tất cả head khi server tắt để tránh tràn khi khởi động lại.
- Khi server khởi động, plugin sẽ làm sạch vùng trước khi spawn head mới.
- Đảm bảo DecentHolograms plugin được cài đặt để hologram hoạt động.
- Các tọa độ vùng phải hợp lệ và không quá lớn để tránh lag.
- Texture head phải là base64 hợp lệ nếu sử dụng.
