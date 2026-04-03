# AD NETWORK & BUILD – Playable Ads

File tham khảo cho skill `playable-ads-html5`.

Chỉ đọc file này khi task liên quan tới:
- CTA
- ad network specs
- MRAID / DAPI / FbPlayableAd / ExitApi
- build single-file
- packaging / ZIP
- QA trước submit
- submit ad


---


## IMPORTANT

⚠️ **BẢNG SPEC VÀ API TRONG FILE NÀY CHỈ LÀ GUIDANCE. VERIFY BEFORE SUBMIT.**

Các network thay đổi rất nhanh về:
- file size limit
- packaging rule
- CTA hook
- preview wrapper
- validator rule
- asset restrictions

Luôn verify lại:
- docs chính thức hiện tại của network
- creative template / preview tool hiện tại
- lỗi validator thực tế sau upload

Không coi file này là nguồn chân lý vĩnh viễn.
Đây là file định hướng để code đúng kiến trúc và giảm lỗi submit.


---


## CORE PRINCIPLE

Mọi playable production phải đạt các điều kiện sau:
- mobile-first
- self-contained
- không external request
- CTA không dính trực tiếp vào scene code
- build / packaging có thể đổi theo network, nhưng gameplay architecture không đổi

Single-file là mặc định ưu tiên số một.
Nếu network yêu cầu ZIP hoặc template riêng, chỉ thay packaging layer, không phá gameplay layer.


---


## COMMON NETWORK PATTERNS

| Network / Wrapper | Packaging thường gặp | CTA path thường gặp | Notes |
|---|---|---|---|
| Meta / Facebook-style playable wrappers | Single HTML hoặc ZIP | `FbPlayableAd.onCTAClick()` | Verify wrapper hiện tại trước submit |
| Google Ads HTML5 / App campaigns | Thường là ZIP | `ExitApi.exit()` | `exitapi.js` phải include đúng cách trong `<head>` |
| MRAID-based networks | Single HTML hoặc ZIP | `mraid.open(url)` hoặc `mraid.openStoreURL()` | Phải đợi `ready` / `stateChange` đúng chuẩn |
| DAPI-based wrappers | Tùy network | `dapi.openStoreUrl()` | Chỉ dùng khi wrapper hiện tại thực sự cấp DAPI |

### Non-negotiable rules
- Không dùng `<a href>` làm CTA production path.
- Không dùng `window.location`, JS redirect, hay clickthrough tự phát.
- Không để scene code gọi trực tiếp vendor API.
- Không assume cùng một creative sẽ chạy giống nhau trên mọi wrapper.
- Không trộn `DAPI` và `MRAID` bừa bãi nếu network docs nói không nên.


---


## ADBRIDGE CONTRACT

### Scene code chỉ được gọi:
- `AdBridge.init()`
- `AdBridge.markReady()`
- `AdBridge.markGameEnd()`
- `AdBridge.openCTA()`
- `AdBridge.canOpenCTA()`

### Bắt buộc
- Gameplay code **không được gọi trực tiếp** `mraid`, `FbPlayableAd`, `ExitApi`, `dapi`.
- CTA button **chỉ gọi** `AdBridge.openCTA()`.
- `window.open()` **chỉ được tồn tại cho local/dev fallback**, không được là production CTA path chính.
- Bridge phải fail-safe: thiếu vendor API cũng không được làm game crash.


---


## GAME USAGE TEMPLATE

```javascript
function createCTAButton(scene) {
  const { width, height } = scene.cameras.main;

  const btn = scene.add.rectangle(width / 2, height - 120, 280, 70, 0x00cc44, 1)
    .setInteractive()
    .setStrokeStyle(3, 0xffffff);

  const btnText = scene.add.text(width / 2, height - 120, 'INSTALL NOW', {
    fontSize: '28px',
    fontFamily: 'Arial, sans-serif',
    fontStyle: 'bold',
    color: '#ffffff'
  }).setOrigin(0.5);

  btn.on('pointerdown', () => {
    AdBridge.openCTA();
  });
}
```


---


## SAFE ADBRIDGE TEMPLATE

```javascript
const IS_DEV =
  location.hostname === 'localhost' ||
  location.hostname === '127.0.0.1' ||
  location.protocol === 'file:';

const AdBridge = {
  storeUrl: 'https://apps.apple.com/app/id123456789',
  isInitialized: false,
  isMraidReady: false,

  init() {
    if (typeof mraid !== 'undefined') {
      if (typeof mraid.getState === 'function') {
        const state = mraid.getState();

        this.isMraidReady =
          state === 'default' ||
          state === 'expanded' ||
          state === 'resized';

        if (!this.isMraidReady && typeof mraid.addEventListener === 'function') {
          mraid.addEventListener('ready', () => {
            this.isMraidReady = true;
          });
        }
      } else {
        // mraid tồn tại nhưng không có getState() — wrapper lạ, không block CTA
        this.isMraidReady = true;
      }
    } else {
      this.isMraidReady = true;
    }

    this.isInitialized = true;
  },

  markReady() {
    // Điền network-specific ready hook ở đây nếu wrapper hiện tại yêu cầu.
    // Mặc định giữ no-op an toàn.
  },

  markGameEnd() {
    if (typeof window.gameEnd === 'function') {
      window.gameEnd();
    }
  },

  canOpenCTA() {
    if (typeof FbPlayableAd !== 'undefined' && typeof FbPlayableAd.onCTAClick === 'function') {
      return true;
    }

    if (typeof ExitApi !== 'undefined' && typeof ExitApi.exit === 'function') {
      return true;
    }

    if (typeof dapi !== 'undefined' && typeof dapi.openStoreUrl === 'function') {
      return true;
    }

    if (
      typeof mraid !== 'undefined' &&
      typeof mraid.open === 'function' &&
      this.isMraidReady
    ) {
      return true;
    }

    if (
      typeof mraid !== 'undefined' &&
      typeof mraid.openStoreURL === 'function' &&
      this.isMraidReady
    ) {
      return true;
    }

    return IS_DEV;
  },

  openCTA() {
    if (typeof FbPlayableAd !== 'undefined' && typeof FbPlayableAd.onCTAClick === 'function') {
      FbPlayableAd.onCTAClick();
      return true;
    }

    if (typeof ExitApi !== 'undefined' && typeof ExitApi.exit === 'function') {
      ExitApi.exit();
      return true;
    }

    if (typeof dapi !== 'undefined' && typeof dapi.openStoreUrl === 'function') {
      dapi.openStoreUrl();
      return true;
    }

    if (
      typeof mraid !== 'undefined' &&
      typeof mraid.openStoreURL === 'function' &&
      this.isMraidReady
    ) {
      mraid.openStoreURL();
      return true;
    }

    if (
      typeof mraid !== 'undefined' &&
      typeof mraid.open === 'function' &&
      this.isMraidReady
    ) {
      mraid.open(this.storeUrl);
      return true;
    }

    // ⚠️ DEV ONLY fallback – không dùng trên production
    if (IS_DEV) {
      window.open(this.storeUrl, '_blank');
      return true;
    }

    return false;
  }
};
```

### Bridge rules
- Gọi `AdBridge.init()` sớm trong boot.
- Gọi `AdBridge.markReady()` khi playable đã sẵn sàng cho user chơi.
- Gọi `AdBridge.markGameEnd()` khi end card / kết quả chính xuất hiện.
- CTA button chỉ gọi `AdBridge.openCTA()`.
- Không để gameplay crash nếu vendor API không tồn tại.
- Không để production success path phụ thuộc vào `window.open()`.


---


## MRAID SAFETY RULE

Nếu wrapper là MRAID:
- Đợi `ready` trước khi coi bridge là sẵn sàng.
- Tôn trọng `stateChange` nếu wrapper/network yêu cầu.
- Dùng `mraid.open()` hoặc `mraid.openStoreURL()` cho clickthrough.
- Không dùng hyperlink / `window.location` thay cho MRAID clickthrough.
- Không assume `mraid.js` policy giống nhau giữa mọi network; verify wrapper hiện tại trước submit.


---


## GOOGLE-SPECIFIC NOTES

Nếu target là Google Ads HTML5 / App campaigns:
- Packaging thường là ZIP.
- `ExitApi.exit()` là pattern thường gặp cho custom CTA.
- `exitapi.js` nên được include trực tiếp trong `<head>`, không inject động.
- Dùng local assets, không external references.
- Verify lại:
  - dimension / orientation đang được chấp nhận
  - font restrictions
  - current validator rules


---


## PRODUCTION PACKAGING RULE

### Production defaults
- Ưu tiên single-file `index.html`
- CSS inline trong `<style>`
- JS inline hoặc bundle thành output duy nhất
- Asset inline hoặc bundle local
- Không CDN
- Không remote font
- Không runtime fetch / XHR / dynamic external asset load
- Không sourcemap
- Không console debug
- Không dev helper thừa

### Nếu network chấp nhận ZIP
ZIP chỉ là lớp packaging. Bên trong vẫn phải giữ tư duy:
- local-only assets
- no external request
- CTA qua AdBridge
- predictable layout
- mobile-safe runtime


---


## VITE SINGLE-FILE TEMPLATE

```javascript
import { defineConfig } from 'vite';
import { viteSingleFile } from 'vite-plugin-singlefile';

export default defineConfig({
  plugins: [viteSingleFile()],
  build: {
    target: 'es2015',
    assetsInlineLimit: 100000000,
    cssCodeSplit: false,
    sourcemap: false,
    minify: 'terser'
  }
});
```


---


## BUILD WORKFLOW

1. Nén và dọn asset trước khi build
2. Xoá asset thừa
3. Build local bundle (`npm run build`)
4. Kiểm tra output đúng format network yêu cầu
5. Mở Network tab để chắc chắn zero external request
6. Test local trên mobile browser
7. Test bằng preview / validator của network
8. Kiểm tra file size
9. Submit


---


## PRODUCTION QA CHECKLIST

- [ ] File size đúng budget network hiện tại
- [ ] Không external request
- [ ] Không sourcemap
- [ ] Không `console.log`, `console.warn`, debug UI
- [ ] CTA chỉ đi qua `AdBridge.openCTA()`
- [ ] Scene code không gọi vendor API trực tiếp
- [ ] `window.open()` chỉ tồn tại cho local/dev fallback
- [ ] Touch hoạt động đúng trên iPhone và Android
- [ ] Responsive portrait + landscape rõ ràng, hoặc có rotate overlay
- [ ] Âm thanh mute mặc định, unlock sau first gesture
- [ ] Load nhanh trên mạng di động
- [ ] Không crash khi vendor API không tồn tại
- [ ] End card + replay hoạt động đúng nhịp
- [ ] Preview tool / validator của network đã pass


---


## FINAL PRINCIPLE

Network integration là lớp ngoài.
Gameplay loop là lõi.

Đừng viết game dính chặt vào wrapper.
Hãy khóa toàn bộ CTA / ready / game-end logic vào AdBridge để:
- dễ test local
- dễ port giữa các network
- dễ sửa khi wrapper đổi
- giảm nguy cơ fail submit


---


## NGUỒN THAM KHẢO

- [Google Ads Help: HTML5/Playable ads for App campaigns](https://support.google.com/google-ads/answer/9981650)
- [Google Ads Help: Fix issues with HTML5 assets for App campaigns](https://support.google.com/google-ads/answer/12771973)
- [IAB Tech Lab: MRAID](https://iabtechlab.com/standards/mobile-rich-media-ad-interface-definitions-mraid/)
- [Unity Grow / ironSource: MRAID requirements](https://docs.unity.com/grow/is-ads/user-acquisition/creatives/mraid-requirements)
- [ironSource Knowledge Center: MRAID requirements](https://developers.is.com/ironsource-mobile/air/direct-deals/mraid/)

> `FbPlayableAd.onCTAClick()` được giữ như common wrapper path, nhưng luôn **verify trong preview/submission wrapper hiện tại**.
> File này viết theo hướng "ít claim cứng, nhiều guardrail đúng" để dùng bền hơn.