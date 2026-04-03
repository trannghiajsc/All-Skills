# 3D LIGHT PLAYABLE ADS – REFERENCE

File tham khảo cho SKILL `playable-ads-html5` khi làm Playable Ads đồ hoạ 3D web.
Web 3D ở Playable Ads có ranh giới sống còn cực kỳ mong manh với Load Time, Runtime FPS, và File Size Budget.

---

## TRUE 3D DECISION GATE

- Nếu mechanic có thể bán fantasy tốt bằng Phaser 2.5D / fake depth / isometric, **KHÔNG dùng true 3D**.
- Chỉ dùng Three.js khi gameplay thực sự cần perspective camera, mesh interaction, hoặc spatial depth thật.
- Với playable ads, fake-3D thường tốt hơn true 3D về load time, FPS, và file size.

---

## TECH STACK CHO 3D

- **Engine Bắt Buộc:** **Three.js** là mặc định duy nhất. Không dùng engine khác (PlayCanvas, Babylon) trừ khi user chỉ định rõ.
- **Cấm Unity Export:** File Unity WebGL quá khổng lồ, startup parser time giết chết CTR trên thiết bị yếu.
- **Logic Vật Lý:** Tự fake physics bằng toán học / custom tween. Tuyệt đối không kéo physics engine chuyên dụng (Ammo/Cannon/Oimo).

---

## DEFAULT THREE.JS RENDERER RULE

```javascript
const renderer = new THREE.WebGLRenderer({
    antialias: false,
    alpha: false,
    powerPreference: 'high-performance'
});
renderer.shadowMap.enabled = false;
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 1.25));
```

- Dùng **1 renderer duy nhất** cho toàn bộ playable.
- Không dùng nhiều canvas hoặc nhiều render pass.

---

## HARD BUDGETS (TUYỆT ĐỐI TUÂN THỦ)

| Metric | Mục tiêu | Trần tối đa |
|---|---|---|
| **Triangles** | < 10k | 20k |
| **Draw Calls** | < 20 | 40 |
| **Materials** | ≤ 3 | 5 |
| **Textures** | 1 atlas | 3 texture nhỏ |

Draw calls và material count nhiều khi giết FPS nhanh hơn triangle count.

---

## VISUAL DISCIPLINE & ASSETS

### Fake Lighting (Bake Tốt Hơn Realtime)
- **CẤM realtime lights + cast shadows.**
- **Texture Baking:** Mọi Shadow/AO phải được bake vào BaseColor texture từ Blender trước khi export.
- **Unlit Materials:** Ưu tiên dùng `MeshBasicMaterial`.
- **Matcaps:** Dùng 1 ảnh Matcap để giả lập phản chiếu kim loại/nhựa — cực rẻ, chỉ tốn 1 texture nhỏ.

### Texture / Materials
- Kích thước: tối đa **256×256**, đôi khi **512×512** nếu cận cảnh.
- Gộp tất cả UV vào **1 Texture Atlas** để giảm draw calls.
- Dùng lossy JPG compress mạnh tay. Cấm bưng PNG lớn (trừ khi cần alpha).

### Asset Bloat BANS (CẤM)
- **Cấm DRACO / KTX2 / Basis loaders:** Module wasm/loader kèm theo phá size budget và workflow single-file.
- **Cấm skeletal animation nặng:** Hạn chế số bone/keyframe. Ưu tiên tween Scale/Rotate đơn giản.
- **Cấm HDRI / environment map lớn.**
- **Cấm video texture.**

---

## OVERDRAW BANS

- Không dùng nhiều plane trong suốt chồng lên nhau.
- Không dùng particle alpha dày đặc.
- Không dùng full-screen fog / glow / fade liên tục trong gameplay.
- Không dùng video texture.
- Không dùng HDRI / environment map lớn.

Alpha overdraw là nguyên nhân chết FPS phổ biến nhất trong 3D ads — thường còn nguy hiểm hơn cả triangle count.

---

## CAMERA RULE

- **Mặc định dùng camera cố định.** Đây là lựa chọn an toàn nhất cho playable ads.
- Chỉ dùng OrbitControls nếu brief thật sự yêu cầu.
- Nếu có controls, phải khóa chặt `minZoom`, `maxZoom`, `maxAzimuthAngle`, `minPolarAngle` để chặn user trượt tay văng khỏi world.
- Nếu gameplay không cần perspective thật, ưu tiên `OrthographicCamera` hoặc fake depth.

---

## RUNTIME STABILITY (GUARDRAILS CHO WEBVIEW)

### 1. Tab Lifecycle
- **Visibility Change:** Lắng nghe `visibilitychange`. PAUSE hàm `requestAnimationFrame` + MUTE audio khi `document.hidden`. Tick loop chạy nền = crash WebView hoặc nóng máy.

### 2. Touch UX & Safe Area
- Ưu tiên **one-thumb loop** (1 ngón điều khiển hết), **portrait-first**.
- Nút CTA / UI quan trọng nên dùng DOM overlay với CSS `env(safe-area-inset-*)` chống bị che bởi notch.
- Không cố render UI bằng TextGeometry 3D.

### 3. Resize / Orientation
- Lắng nghe `window.onresize` để cập nhật `camera.aspect` và `renderer.setSize`.
- Phải xử lý xoay màn hình mượt mà.

### 4. Cấm Heavy Post-Processing
- Tuyệt đối không dùng EffectComposer / Bloom / SSAO / DoF / SSR.
- FX fake bằng sprite quầng sáng hoặc mesh mờ nếu cần.

---

## MEMORY & CLEANUP RULE

- **Không tạo** `Vector3`, `Euler`, `Quaternion`, object tạm mới mỗi frame nếu có thể reuse.
- **Khi restart hoặc rời scene:** phải `dispose()` geometry, material, texture.
- **Không giữ** model/texture thừa trong memory sau khi end card hiện.
- **Không để render loop tiếp tục chạy** khi game đã kết thúc mà chỉ còn CTA tĩnh.
