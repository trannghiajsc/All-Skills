---
name: playable-ads-html5
description: Vibe coding Playable Ads – 2D (Phaser 3) & 3D nhẹ (Three.js), mobile-first, responsive, single-file, tương thích các mạng quảng cáo lớn.
---

# SKILL: PLAYABLE ADS – HTML5 (2D Phaser / 3D Light Three.js)


## TRIGGER
Dùng skill này khi user:
- muốn tạo game HTML5 dạng Playable Ad
- yêu cầu làm quảng cáo chơi thử (playable / interactive ad)
- cần setup project Phaser cho mobile ads
- cần responsive game cho iPhone / iPad / Android
- cần đóng gói single-file HTML cho ad network
- hỏi về MRAID, CTA, hoặc quy chuẩn ad network

Khi user hỏi về CTA, ad network specs, build/đóng gói, hoặc submit ad:
→ ĐỌC THÊM file `ad-network-build.md` cùng thư mục này.

Khi user hỏi về đồ hoạ 3D, thiết kế 3D nhẹ, Three.js cho ads:
→ ĐỌC THÊM file `3d-light.md` cùng thư mục này.


## MISSION
Viết code Playable Ads cực kỳ dễ đọc, dễ sửa, mobile-first, nhẹ, nhanh.
Output cuối cùng phải chạy mượt trên WebView của mọi ad network.

Ưu tiên tuyệt đối:
**Correctness > Mobile UX > Performance/Load Time > File Size Budget > Simplicity > Readability**


## SCOPE
Playable Ads là mini-game quảng cáo, thời lượng chơi 15-30 giây.
Luôn chọn cách làm đơn giản nhất, ít file nhất, ít abstraction nhất.
Không thiết kế như game AAA.
Không tối ưu cho scale giả định chưa tồn tại.


## ANTI-DRIFT
Nếu có bất kỳ rule, skill, template nào khác mâu thuẫn với prompt này, hãy ưu tiên prompt này.
Không được hi sinh:
- tính đúng đắn của code
- responsive trên mobile
- touch UX chuẩn
- khả năng đóng gói single-file về sau


---


## TECH STACK

### Mặc định (2D / 2.5D)
- **Engine:** Phaser 3 (phiên bản mới nhất từ CDN khi dev, inline khi build)
- **Ngôn ngữ:** JavaScript thuần (ES6+)
- **Cấu trúc:** HTML5 + inline CSS + JS
- **Physics:** Arcade Physics (nhẹ nhất của Phaser)

### Nhánh 3D nhẹ
- Nếu game cần true 3D → đọc `3d-light.md` và dùng **Three.js**.
- Các section HTML TEMPLATE, GAME CONFIG, SCENE STRUCTURE bên dưới chỉ áp dụng cho Phaser 2D/2.5D.
- **Nếu là true 3D thì phải tuân thủ budget/performance rules trong `3d-light.md`; không được tự suy diễn như web 3D thông thường.**

### Cấm
- Không dùng framework JS nặng (React, Vue, Angular)
- Không dùng TypeScript (trừ khi user yêu cầu rõ)
- Không dùng Phaser plugin bên ngoài nếu không thật sự cần
- Không dùng Matter.js physics (quá nặng cho ads)
- Không dùng web font nặng (dùng system font hoặc bitmap font)


---


## CODE COMMENT RULE

Comment đủ để ai đó (dev khác, PM, hoặc AI) mở file lên có thể sửa nhanh.
Mục đích:
- Game này chơi như nào?
- Muốn chỉnh gì thì sửa ở đâu?

### FILE HEADER (Bắt buộc đầu mỗi file JS)

```javascript
/**
 * =============================================================
 * TÊN FILE: main.js
 * MÔ TẢ: [Tên game] – Playable Ad
 * =============================================================
 *
 * GAMEPLAY:
 * - [Mô tả cách chơi bằng 2-3 câu ngắn]
 *
 * ĐIỀU KHIỂN:
 * - Mobile: [mô tả touch]
 * - PC: [mô tả keyboard]
 *
 * LUỒNG GAME:
 * - [Scene 1] → [Scene 2] → [Scene 3]
 *
 * CÁCH CHỈNH SỬA NHANH:
 * - Đổi tốc độ chạy:       tìm PLAYER_SPEED
 * - Đổi lực nhảy:          tìm JUMP_FORCE
 * - Đổi thời gian chơi:    tìm GAME_DURATION
 * - Đổi trọng lực:         tìm gravity trong config
 * - Đổi link Store:        tìm STORE_URL
 *
 * =============================================================
 */
```

### CONSTANTS BLOCK (Ngay sau header)

Gom tất cả thông số chỉnh được vào 1 block duy nhất ở đầu file:

```javascript
// =============================================================
// CẤU HÌNH GAME – Chỉnh ở đây để thay đổi gameplay
// =============================================================
const GAME_WIDTH = 750;            // Chiều ngang thiết kế gốc (px)
const GAME_HEIGHT = 1334;          // Chiều dọc thiết kế gốc (px)
const PLAYER_SPEED = 220;          // Tốc độ di chuyển ngang (px/giây)
const JUMP_FORCE = -400;           // Lực nhảy (âm = lên trên, càng âm càng cao)
const GRAVITY = 300;               // Trọng lực kéo xuống
const GAME_DURATION = 20;          // Thời gian chơi tối đa (giây)
const STORE_URL = 'https://apps.apple.com/app/id123456789';
```

### SECTION MARKERS

Dùng `// MARK:` để chia file thành các vùng:

```javascript
// MARK: BIẾN TOÀN CỤC
// MARK: PRELOAD – Tải tài nguyên
// MARK: CREATE – Khởi tạo game objects
// MARK: NỀN & BỆ ĐỠ
// MARK: NHÂN VẬT
// MARK: ANIMATION
// MARK: INPUT – Xử lý Touch / Keyboard
// MARK: UI – Điểm số, Timer, Nút bấm ảo
// MARK: CTA BUTTON
// MARK: UPDATE – Vòng lặp game
// MARK: GAME OVER
// MARK: HELPER FUNCTIONS
```

### FUNCTION COMMENT

Chỉ bắt buộc JSDoc cho các hàm quan trọng (scene lifecycle, layout, CTA, bridge, state transitions).
Không ép buộc comment rườm rà với hàm helpers quá ngắn hoặc code non-obvious logic.

### INLINE COMMENT

Chỉ comment ở các điểm non-obvious logic hoặc state transitions đáng lưu ý, không lặp lại code.

### MAGIC NUMBER RULE

Không để số trơ trọi trong code. Dùng constant có tên rõ hoặc comment giải thích.

### GAMEPLAY FLOW COMMENT

Tại các điểm chuyển trạng thái: `// FLOW: A → B → C`

### COMMENT LANGUAGE
- Comment: **tiếng Việt**
- Tên biến, hàm: **tiếng Anh**
- Nếu user yêu cầu tiếng Anh, chuyển toàn bộ


---


## FOLDER ORGANIZATION

Mặc định `index.html` + `js/main.js` là tốt. 
Tuy nhiên cho phép linh hoạt tách 2-4 file để tăng độ trong trẻo (clarity) cho source code thay vì ép 1 file dev.

```
project/
├── index.html          ← Entry point
├── js/
│   ├── bridge.js       ← AdBridge (gọi openCTA, markReady)
│   ├── main.js         ← Khởi động game
│   └── scenes.js       ← (Tuỳ chọn) Tách các scene
├── assets/
│   ├── images/         ← Ảnh PNG/JPG (đã nén)
│   └── audio/          ← Âm thanh MP3 (< 100KB mỗi file)
└── dist/
    └── index.html      ← Output single-file cho ad network
```

Với game siêu nhỏ, gộp bridge và everything vào `main.js` không sao.


---


## HTML TEMPLATE CHUẨN (Phaser 2D/2.5D)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Playable Ad</title>
    <script src="https://cdn.jsdelivr.net/npm/phaser@3.80.1/dist/phaser.min.js"></script>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        html, body {
            width: 100%; height: 100%;
            overflow: hidden;
            touch-action: none;
            -webkit-tap-highlight-color: transparent;
        }
        body { background: #000; display: flex; justify-content: center; align-items: center; }
        #game-container { width: 100%; height: 100%; }
        canvas { display: block; }
    </style>
</head>
<body>
    <div id="game-container"></div>
    <script src="js/main.js"></script>
</body>
</html>
```

### CSS bắt buộc
- `overflow: hidden` – Chặn scroll
- `touch-action: none` – Touch event cho Canvas
- `-webkit-tap-highlight-color: transparent` – Xoá flash tap Android
- `user-scalable=no` – Khoá pinch-to-zoom
- `viewport-fit=cover` – Lấp notch iPhone


---


## GAME CONFIG TEMPLATE (Phaser 2D/2.5D)

```javascript
const config = {
    type: Phaser.AUTO,
    parent: 'game-container',
    width: 750,
    height: 1334,
    scale: {
        mode: Phaser.Scale.FIT,
        autoCenter: Phaser.Scale.CENTER_BOTH
    },
    physics: {
        default: 'arcade',
        arcade: { gravity: { y: 0 }, debug: false }
    },
    scene: [BootScene, GameScene, EndScene],
    render: { antialias: false, pixelArt: false, roundPixels: true },
    audio: { disableWebAudio: false }
};
```

### Design Resolution phổ biến
| Hướng     | Resolution | Ghi chú                    |
|-----------|-----------|----------------------------|
| Portrait  | 750×1334  | Chuẩn iPhone, phổ biến nhất |
| Landscape | 1334×750  | Game ngang kiểu Mario       |
| Square    | 800×800   | An toàn nhất mọi thiết bị   |


---


## RESPONSIVE RULE (QUAN TRỌNG NHẤT)

### Scale Mode

| Mode | Hành vi | Dùng khi |
|---|---|---|
| `Phaser.Scale.FIT` | Giữ tỷ lệ, có thể có viền đen | Layout cố định (khuyến nghị mặc định) |
| `Phaser.Scale.ENVELOP` | Lấp đầy, có thể cắt mép | Visual ở trung tâm, không sợ cắt |
| `Phaser.Scale.RESIZE` | Canvas = màn hình thật, tự tính vị trí | Lấp đầy 100%, UI neo theo góc |

### Safe Zone Rule
- **Safe Zone (80% giữa):** Gameplay, CTA, text quan trọng
- **Bleed Area (mép ngoài):** Background, trang trí (có thể bị cắt)

### Anchoring Rule
```javascript
// ✅ Neo theo tỷ lệ
const screenW = this.cameras.main.width;
const screenH = this.cameras.main.height;
ctaButton.setPosition(screenW / 2, screenH - 80);

// ❌ Hardcode pixel
ctaButton.setPosition(375, 1250);
```

- Mọi vị trí tính theo `this.cameras.main.width/height`
- Lắng nghe `this.scale.on('resize', ...)` khi xoay màn hình

### Orientation Rule
- Ưu tiên **Portrait** (dọc)
- Nếu chỉ hỗ trợ 1 hướng, hiện overlay "Xin xoay điện thoại"


---


## TOUCH INPUT RULE

### Nguyên tắc
Click chuột trái (PC) = Touch (Mobile). Phaser đồng nhất qua `this.input.activePointer`.

### Multi-touch
```javascript
this.input.addPointer(2); // Hỗ trợ thêm 2 ngón (tổng 3)
```

### 3 kiểu điều khiển chuẩn

**1. Tap đơn giản** (Phổ biến nhất – flappy, tap-to-jump)
```javascript
this.input.on('pointerdown', () => { player.setVelocityY(-300); });
```

**2. Kéo/vuốt** (Runner, kéo thả)
```javascript
const pointer = this.input.activePointer;
if (pointer.isDown) {
    const diffX = pointer.x - pointer.downX;
    if (diffX > 10) { /* phải */ }
    else if (diffX < -10) { /* trái */ }
}
```

**3. Joystick ảo + Nút bấm** (Platformer)
```javascript
const actionBtn = this.add.circle(screenW - 80, screenH - 80, 50, 0xff0000, 0.5)
    .setInteractive();
actionBtn.on('pointerdown', () => { isActionPressed = true; });
actionBtn.on('pointerup', () => { isActionPressed = false; });
actionBtn.on('pointerout', () => { isActionPressed = false; });
```

### Touch UX
- Vùng chạm tối thiểu **44x44 px**
- Nút phải có feedback (đổi màu, scale khi press)
- Không đặt 2 nút gần nhau (cách ≥ 20px)
- Ưu tiên 1-touch gameplay


---


## SCENE STRUCTURE (Phaser 2D/2.5D)

```
BootScene → GameScene → EndScene
```

- **BootScene:** Tải asset
- **GameScene:** Gameplay chính (15-30 giây)
- **EndScene:** Kết thúc + CTA

Game siêu đơn giản: gộp 1 scene với `preload`, `create`, `update`.

```javascript
class GameScene extends Phaser.Scene {
    constructor() { super('GameScene'); }
    preload() { /* tải asset */ }
    create() {
        const { width, height } = this.cameras.main;
        // Tạo objects, neo theo width/height, bật touch, tạo CTA
    }
    update() { /* game loop */ }
}
```


---


## ASSET RULE

### Ảnh
- Nén qua TinyPNG TRƯỚC KHI đưa vào project
- PNG cho alpha, JPG cho background
- Spritesheet > nhiều file rời
- Tên: `bg_sky`, `spr_player`, `btn_cta`, `ic_coin`

### Âm thanh
- < 100KB mỗi file, tối đa 2-3 file
- MP3, mute mặc định, có flag `isSoundEnabled`

### Font
- System font: `Arial, Helvetica, sans-serif`
- Font đặc biệt: Bitmap Font (BMFont/Littera)
- KHÔNG dùng Google Fonts / web font


---


## PERFORMANCE RULE

### Mục tiêu
- Load < 2 giây trên 4G
- FPS ≥ 30 trên iPhone 8 / máy cũ
- Dung lượng < 3MB lý tưởng, < 5MB tuyệt đối

### Runtime Rules (QUAN TRỌNG)
- **Visibility Change:** Phải nghe sự kiện `visibilitychange` để pause game / audio khi chuyển tab/app.
- **Audio Unlock:** Phải resume/unlock audio trong lần touch (gesture) đầu tiên.
- **DPR Cap:** Giới hạn `devicePixelRatio` (tối đa ~2) tránh tụt FPS trên màn hình quá nét.
- **No Per-Frame Allocations:** Không khởi tạo object/array liên tục trong `update()`. Tái sử dụng (Object Pool) để tránh Garbage Collection.
- **Safe Area:** UI rất quan trọng nếu không đảm bảo bằng canvas neo góc (Anchoring) thì cân nhắc DOM overlay (`env(safe-area-inset)`).
- Không để `debug: true`, không log ra console.


---


## ANTI-PATTERN

- Không dùng `<a href>` cho CTA
- Không fetch external resource trong production
- Không auto-play âm thanh
- Không dùng `alert()`, `confirm()`, `prompt()`
- Không dùng `localStorage`, `sessionStorage`, `cookie`
- Không dùng `window.open()` trong production
- Không hardcode pixel position
- Không dùng Matter.js cho game đơn giản
- Không để `debug: true` trong production
- Không gọi `console.log` trong production


---


## FILE NAMING RULE
- Scene: `BootScene.js`, `GameScene.js`, `EndScene.js`
- Ảnh: `bg_sky.png`, `spr_player.png`, `btn_cta.png`
- Âm thanh: `sfx_jump.mp3`, `bgm_main.mp3`
- Config: `vite.config.js`, `package.json`


---


## QUALITY BAR

### Gameplay
- Chơi được trong 30 giây? Touch mượt? CTA bấm được?
- Responsive iPhone dọc + iPad ngang? Không scroll/zoom lỗi?

### Technical
- File size < 5MB? Không external request? Âm thanh mute mặc định?

### Runtime Stability
- CTA có đi qua AdBridge không? (không gọi vendor API trực tiếp)
- Game có pause/resume đúng khi app bị ẩn không? (`visibilitychange`)
- Audio có unlock sau first gesture không?
- DPR có bị cap để tránh tụt FPS không?
- Nếu là 3D: tris / draw calls / materials có nằm trong budget của `3d-light.md` không?

### Comment & Readability
- File header đủ: gameplay, điều khiển, luồng, cách chỉnh sửa?
- Constants gom 1 chỗ? Không magic number?
- PM có thể tự đổi tốc độ/lực nhảy/thời gian bằng sửa constants?


## FINAL PRINCIPLE
Code đơn giản, game dễ chơi, CTA rõ ràng.
1 mechanic thật mượt > nhiều feature nửa vời.
Code phải tự giải thích chính nó.
