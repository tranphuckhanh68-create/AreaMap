# AreaMap

Repo của app AreaMap, app đo diện tích đất trên iPhone. Hiện có design token: các biến thiết kế của app (iOS, khung 390 × 844), lấy từ trang Foundation trong tệp Figma "AreaMap-M001". Lấy ngày 19/12/2026.

| Tệp | Dùng để |
|---|---|
| `design-tokens/tokens.json` | Nguồn gốc, giữ nguyên tên biến trong Figma. Sửa ở đây. |
| `design-tokens/tokens.css` | Biến CSS, tự sinh từ `tokens.json`. Không sửa tay. |
| `design-tokens/build.mjs` | Sinh lại `tokens.css` và báo lỗi nếu token trỏ sai. |

## Chọn token nào

Màu chia 2 cấp, cấp sau trỏ về cấp trước:

```
palette          semantic
brand/500    →   surface/brand/primary
#3dbe7e          nền màu thương hiệu (xanh lá)
```

1. Trên màn hình, dùng token **semantic** theo vai trò: surface là nền, text & icon là chữ và icon, stroke là viền và đường vẽ trên bản đồ.
2. Không dùng thẳng **palette**. Palette chỉ để semantic trỏ vào.
3. App chỉ có giao diện tối, đặt trên bản đồ vệ tinh. Nền là lớp kính mờ (`surface/neutral/alpha-*` cùng effect `Glass/primary`), nên chữ chính là màu trắng.

Khoảng cách dùng `gap & margin`, bo góc dùng `corner radius`, không dùng `root`. Chữ dùng cả kiểu chữ (ví dụ `body/13px/regular`), không ghép lẻ cỡ chữ với chiều cao dòng. Số đo (diện tích, chu vi) dùng kiểu `metric/*` với font Oxanium.

```css
@import './design-tokens/tokens.css';

.save-button {
  background: var(--am-accent-gradient);
  height: var(--am-layout-control-md);
  padding: 0 var(--am-gap-margin-24);
  border-radius: var(--am-corner-radius-full);
}

.map-panel {
  background: var(--am-surface-neutral-alpha-dark-md);
  border: var(--am-border-1) solid var(--am-stroke-glass-primary);
  border-radius: var(--am-corner-radius-32);
}
```

Bộ semantic chỉ có một mode (tên "Value" trong Figma), nên `tokens.css` không có `data-theme`. `tokens.css` không kèm font, dự án cần tự nạp Geist và Oxanium.

## Cập nhật khi Figma đổi

1. Sửa giá trị trong `tokens.json`.
2. Chạy `node design-tokens/build.mjs` (không cần cài gói nào).
3. Sửa bảng dưới đây nếu thêm, xoá hoặc đổi giá trị token, rồi commit cả ba tệp.

Cách viết trong `tokens.json`: `{palette.brand.500}` là trỏ tới token khác. Màu có `$extensions.mix` là màu gốc nhân độ mờ, `$value` là kết quả đã tính. `$extensions.usedOnScreens` đánh dấu token đã gắn vào ít nhất một màn.

## Semantic (26)

Cột "Có trên màn" cho biết token đang gắn vào bao nhiêu màn (trong 257 màn đang hiện của tệp). Ô trống nghĩa là đã khai báo nhưng chưa thấy gắn.

| Token Figma | Biến CSS | Giá trị | Có trên màn |
|---|---|---|---|
| stroke/brand/primary | `--am-stroke-brand-primary` | `brand/400` × 56% `#5fca958f` | ✓ 54 |
| stroke/glass/primary | `--am-stroke-glass-primary` | `neutral/100` × 8% `#ffffff14` | ✓ 98 |
| stroke/glass/strong | `--am-stroke-glass-strong` | `neutral/100` × 32% `#ffffff52` | ✓ 5 |
| stroke/map/path-glow | `--am-stroke-map-path-glow` | `neutral/100` `#ffffff` | ✓ 14 |
| stroke/map/polygon | `--am-stroke-map-polygon` | `brand/400` `#5fca95` | ✓ 90 |
| surface/brand/alpha-brand-lg | `--am-surface-brand-alpha-brand-lg` | `brand/500` × 16% `#3dbe7e29` | ✓ 158 |
| surface/brand/primary | `--am-surface-brand-primary` | `brand/500` `#3dbe7e` | ✓ 55 |
| surface/effect/error | `--am-surface-effect-error` | `volcano/red/300` `#ffa39e` | ✓ 1 |
| surface/effect/infor | `--am-surface-effect-infor` | `daybreak blue/300` `#91d5ff` | ✓ 73 |
| surface/effect/success | `--am-surface-effect-success` | `brand/400` `#5fca95` | ✓ 53 |
| surface/effect/warning | `--am-surface-effect-warning` | `volcano/400` `#ff9c6e` | ✓ 42 |
| surface/neutral/alpha-dark-lg | `--am-surface-neutral-alpha-dark-lg` | `neutral/1000` × 64% `#1d202aa3` | ✓ 173 |
| surface/neutral/alpha-dark-md | `--am-surface-neutral-alpha-dark-md` | `neutral/1000` × 40% `#1d202a66` | ✓ 236 |
| surface/neutral/alpha-ligth-lg | `--am-surface-neutral-alpha-ligth-lg` | `neutral/100` × 40% `#ffffff66` | ✓ 1 |
| surface/neutral/alpha-ligth-sm | `--am-surface-neutral-alpha-ligth-sm` | `neutral/100` × 8% `#ffffff14` | ✓ 236 |
| surface/neutral/primary | `--am-surface-neutral-primary` | `neutral/100` `#ffffff` | ✓ 175 |
| surface/neutral/second | `--am-surface-neutral-second` | `neutral/900` `#252935` | ✓ 108 |
| surface/state/error | `--am-surface-state-error` | `volcano/red/400` × 16% `#ff787529` | ✓ 26 |
| surface/state/warning | `--am-surface-state-warning` | `volcano/500` × 16% `#ff7a4529` |  |
| text & icon/brand/primary | `--am-text-icon-brand-primary` | `brand/500` `#3dbe7e` | ✓ 216 |
| text & icon/primary/primary | `--am-text-icon-primary-primary` | `neutral/100` `#ffffff` | ✓ 237 |
| text & icon/primary/second | `--am-text-icon-primary-second` | `neutral/500` `#bcbcbc` | ✓ 233 |
| text & icon/state/error | `--am-text-icon-state-error` | `volcano/red/500` `#ff4d4f` | ✓ 31 |
| text & icon/state/infor | `--am-text-icon-state-infor` | `daybreak blue/500` `#40a9ff` | ✓ 170 |
| text & icon/state/success | `--am-text-icon-state-success` | `brand/400` `#5fca95` | ✓ 2 |
| text & icon/state/warning | `--am-text-icon-state-warning` | `volcano/500` `#ff7a45` | ✓ 44 |

## Palette (80)

Không dùng thẳng trên màn hình, chỉ để token semantic trỏ vào. Biến CSS dạng `--am-brand-500`.

| Dải | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 1000 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| brand | `#edf9f3` | `#d8f2e5` | `#b1e5cb` | `#86d7af` | `#5fca95` | `#3dbe7e` | `#2fa06a` | `#257f54` | `#1a5239` | `#0e2a1e` |  |
| neutral |  | `#ffffff` | `#f8fafb` | `#f3f4f7` | `#e8e9ef` | `#bcbcbc` | `#a2a6b4` | `#838899` | `#73788b` | `#252935` | `#1d202a` |
| volcano |  | `#fff2e8` | `#ffd8bf` | `#ffbb96` | `#ff9c6e` | `#ff7a45` | `#fa541c` | `#d4380d` | `#ad2102` | `#871400` | `#610b00` |
| volcano/red |  | `#fff1f0` | `#ffccc7` | `#ffa39e` | `#ff7875` | `#ff4d4f` | `#f5222d` | `#cf1322` | `#a8071a` | `#820014` | `#5c0011` |
| yellow |  | `#fffbe6` | `#fff1b8` | `#ffe58f` | `#ffd666` | `#ffc53d` | `#faad14` | `#d48806` | `#ad6800` | `#874d00` | `#613400` |
| green |  | `#f6ffed` | `#d9f7be` | `#b7eb8f` | `#95de64` | `#73d13d` | `#52c41a` | `#389e0d` | `#237804` | `#135200` | `#092b00` |
| daybreak blue |  | `#e6f7ff` | `#bae7ff` | `#91d5ff` | `#69c0ff` | `#40a9ff` | `#1890ff` | `#096dd9` | `#0050b3` | `#003a8c` | `#002766` |
| blue |  | `#f0f5ff` | `#d6e4ff` | `#adc6ff` | `#85a5ff` | `#597ef7` | `#2f54eb` | `#1d39c4` | `#10239e` | `#061178` | `#030852` |

## Kích thước (63)

| Nhóm | Token | Giá trị |
|---|---|---|
| root | `0`, `1`, `2`, `3`, `4`, `5`, `6`, `8`, `10`, `12`, `14`, `16`, `18`, `20`, `22`, `24`, `26`, `28`, `32`, `36`, `40`, `44`, `48`, `56`, `60`, `64`, `72`, `80`, `96` | 0px, 1px, 2px, 3px, 4px, 5px, 6px, 8px, 10px, 12px, 14px, 16px, 18px, 20px, 22px, 24px, 26px, 28px, 32px, 36px, 40px, 44px, 48px, 56px, 60px, 64px, 72px, 80px, 96px |
| gap & margin | `2`, `4`, `6`, `8`, `10`, `12`, `14`, `16`, `20`, `24`, `32`, `40`, `48`, `64` | 2px, 4px, 6px, 8px, 10px, 12px, 14px, 16px, 20px, 24px, 32px, 40px, 48px, 64px |
| corner radius | `4`, `8`, `12`, `16`, `20`, `24`, `28`, `32`, `36`, `full` | 4px, 8px, 12px, 16px, 20px, 24px, 28px, 32px, 36px, 999px |
| border | `1`, `2` | 1px, 2px |
| blur | `pill`, `panel` | 20px, 28px |
| layout/ios-390 | `width`, `height` | 390px, 844px |
| layout/icon | `md` | 22px |
| layout | `touch-min` | 44px |
| layout/control | `md`, `lg` | 48px, 60px |

## Biến chữ (37)

| Nhóm | Token | Giá trị |
|---|---|---|
| font-family | `base`, `metric` | Geist, Oxanium |
| font-style | `light`, `regular`, `medium`, `semibold` | 300, 400, 500, 600 |
| font-size | `12`, `13`, `14`, `15`, `16`, `17`, `20`, `28`, `32`, `40`, `44`, `68` | 12px, 13px, 14px, 15px, 16px, 17px, 20px, 28px, 32px, 40px, 44px, 68px |
| letter-spacing | `0`, `minus-200`, `minus-120`, `minus-100`, `minus-60`, `minus-50`, `minus-20`, `plus-60`, `minus-80` | 0px, -2px, -1.2px, -1px, -0.6px, -0.5px, -0.2px, 0.6px, -0.8px |
| line-height | `18`, `20`, `22`, `24`, `28`, `36`, `40`, `48`, `52`, `76` | 18px, 20px, 22px, 24px, 28px, 36px, 40px, 48px, 52px, 76px |

## Kiểu chữ (56)

Geist cho chữ thường, Oxanium cho số đo (diện tích, chu vi, khoảng cách). Dùng class theo kiểu chữ, ví dụ `.am-body-13-regular`.

| Style Figma | Class CSS | Font | Cỡ / dòng | Đậm | Giãn chữ | Có trên màn |
|---|---|---|---|---|---|---|
| heading/h1/light | `.am-heading-h1-light` | Geist | 40px / 48px | 300 | -1.2px |  |
| heading/h1/regular | `.am-heading-h1-regular` | Geist | 40px / 48px | 400 | -1.2px |  |
| heading/h1/medium | `.am-heading-h1-medium` | Geist | 40px / 48px | 500 | -1.2px |  |
| heading/h1/semibold | `.am-heading-h1-semibold` | Geist | 40px / 48px | 600 | -1.2px |  |
| heading/h2/light | `.am-heading-h2-light` | Geist | 32px / 40px | 300 | -0.8px |  |
| heading/h2/regular | `.am-heading-h2-regular` | Geist | 32px / 40px | 400 | -0.8px |  |
| heading/h2/medium | `.am-heading-h2-medium` | Geist | 32px / 40px | 500 | -0.8px |  |
| heading/h2/semibold | `.am-heading-h2-semibold` | Geist | 32px / 40px | 600 | -0.8px |  |
| heading/h3/light | `.am-heading-h3-light` | Geist | 28px / 36px | 300 | -0.6px |  |
| heading/h3/regular | `.am-heading-h3-regular` | Geist | 28px / 36px | 400 | -0.6px |  |
| heading/h3/medium | `.am-heading-h3-medium` | Geist | 28px / 36px | 500 | -0.6px | ✓ 36 |
| heading/h3/semibold | `.am-heading-h3-semibold` | Geist | 28px / 36px | 600 | -0.6px | ✓ 102 |
| heading/h4/light | `.am-heading-h4-light` | Geist | 20px / 28px | 300 | -0.2px |  |
| heading/h4/regular | `.am-heading-h4-regular` | Geist | 20px / 28px | 400 | -0.2px |  |
| heading/h4/medium | `.am-heading-h4-medium` | Geist | 20px / 28px | 500 | -0.2px | ✓ 9 |
| heading/h4/semibold | `.am-heading-h4-semibold` | Geist | 20px / 28px | 600 | -0.2px |  |
| heading/h5/light | `.am-heading-h5-light` | Geist | 17px / 24px | 300 | -0.2px |  |
| heading/h5/regular | `.am-heading-h5-regular` | Geist | 17px / 24px | 400 | -0.2px |  |
| heading/h5/medium | `.am-heading-h5-medium` | Geist | 17px / 24px | 500 | -0.2px | ✓ 133 |
| heading/h5/semibold | `.am-heading-h5-semibold` | Geist | 17px / 24px | 600 | -0.2px |  |
| body/16px/light | `.am-body-16-light` | Geist | 16px / 24px | 300 | 0px |  |
| body/16px/regular | `.am-body-16-regular` | Geist | 16px / 24px | 400 | 0px | ✓ 10 |
| body/16px/medium | `.am-body-16-medium` | Geist | 16px / 24px | 500 | 0px |  |
| body/16px/semibold | `.am-body-16-semibold` | Geist | 16px / 24px | 600 | 0px |  |
| body/15px/light | `.am-body-15-light` | Geist | 15px / 24px | 300 | 0px | ✓ 25 |
| body/15px/regular | `.am-body-15-regular` | Geist | 15px / 24px | 400 | 0px | ✓ 177 |
| body/15px/medium | `.am-body-15-medium` | Geist | 15px / 24px | 500 | 0px | ✓ 29 |
| body/15px/semibold | `.am-body-15-semibold` | Geist | 15px / 24px | 600 | 0px |  |
| body/14px/light | `.am-body-14-light` | Geist | 14px / 22px | 300 | 0px |  |
| body/14px/regular | `.am-body-14-regular` | Geist | 14px / 22px | 400 | 0px | ✓ 31 |
| body/14px/medium | `.am-body-14-medium` | Geist | 14px / 22px | 500 | 0px | ✓ 197 |
| body/14px/semibold | `.am-body-14-semibold` | Geist | 14px / 22px | 600 | 0px |  |
| body/13px/light | `.am-body-13-light` | Geist | 13px / 20px | 300 | 0px |  |
| body/13px/regular | `.am-body-13-regular` | Geist | 13px / 20px | 400 | 0px | ✓ 225 |
| body/13px/medium | `.am-body-13-medium` | Geist | 13px / 20px | 500 | 0px | ✓ 39 |
| body/13px/semibold | `.am-body-13-semibold` | Geist | 13px / 20px | 600 | 0px |  |
| body/12px/light | `.am-body-12-light` | Geist | 12px / 18px | 300 | 0.6px |  |
| body/12px/regular | `.am-body-12-regular` | Geist | 12px / 18px | 400 | 0.6px | ✓ 149 |
| body/12px/medium | `.am-body-12-medium` | Geist | 12px / 18px | 500 | 0.6px | ✓ 12 |
| body/12px/semibold | `.am-body-12-semibold` | Geist | 12px / 18px | 600 | 0.6px | ✓ 42 |
| metric/68px/light | `.am-metric-68-light` | Oxanium | 68px / 76px | 300 | -2px |  |
| metric/68px/regular | `.am-metric-68-regular` | Oxanium | 68px / 76px | 400 | -2px |  |
| metric/68px/medium | `.am-metric-68-medium` | Oxanium | 68px / 76px | 500 | -2px |  |
| metric/68px/semibold | `.am-metric-68-semibold` | Oxanium | 68px / 76px | 600 | -2px | ✓ 49 |
| metric/44px/light | `.am-metric-44-light` | Oxanium | 40px / 52px | 300 | -1px |  |
| metric/44px/regular | `.am-metric-44-regular` | Oxanium | 40px / 52px | 400 | -1px |  |
| metric/44px/medium | `.am-metric-44-medium` | Oxanium | 40px / 52px | 500 | -1px |  |
| metric/44px/semibold | `.am-metric-44-semibold` | Oxanium | 40px / 52px | 600 | -1px | ✓ 24 |
| metric/28px/light | `.am-metric-28-light` | Oxanium | 28px / 36px | 300 | -0.5px |  |
| metric/28px/regular | `.am-metric-28-regular` | Oxanium | 28px / 36px | 400 | -0.5px |  |
| metric/28px/medium | `.am-metric-28-medium` | Oxanium | 28px / 36px | 500 | -0.5px | ✓ 58 |
| metric/28px/semibold | `.am-metric-28-semibold` | Oxanium | 28px / 36px | 600 | -0.5px |  |
| metric/20px/light | `.am-metric-20-light` | Oxanium | 20px / 28px | 300 | -0.2px |  |
| metric/20px/regular | `.am-metric-20-regular` | Oxanium | 20px / 28px | 400 | -0.2px |  |
| metric/20px/medium | `.am-metric-20-medium` | Oxanium | 20px / 28px | 500 | -0.2px | ✓ 59 |
| metric/20px/semibold | `.am-metric-20-semibold` | Oxanium | 20px / 28px | 600 | -0.2px |  |

## Hiệu ứng (5)

| Style Figma | Class CSS | Gồm | Có trên màn |
|---|---|---|---|
| Glass/primary | `.am-effect-glass-primary` | Glass của Figma (frost 100, khúc xạ 0.6, ánh 0.85); CSS chỉ giữ blur nền 22px và viền sáng | ✓ 236 |
| glass/chip | `.am-effect-glass-chip` | Glass của Figma (frost 6, khúc xạ 0.5, ánh 0.55); CSS chỉ giữ blur nền 1.5px và viền sáng | ✓ 67 |
| dropshadown/icon | `.am-effect-dropshadown-icon` | bóng 0px 0px blur 6px `#5fca95` | ✓ 222 |
| intershadown/bottom sheet | `.am-effect-intershadown-bottom-sheet` | bóng trong 0px 1px blur 33.3px `#ffffff40` | ✓ 5 |
| BackgroundBlur/Dialog | `.am-effect-backgroundblur-dialog` | blur nền 24px | ✓ 131 |

## Gradient (5)

Style màu dạng gradient trong Figma. Biến CSS dùng làm `background`.

| Style Figma | Biến CSS | Giá trị | Có trên màn |
|---|---|---|---|
| primry/Accent Gradient | `--am-accent-gradient` | `linear-gradient(0deg, #86d7af 0%, #3dbe7e 100%)` | ✓ 201 |
| primry/Ember Glow | `--am-ember-glow` | `radial-gradient(circle, #3dbe7e8c 0%, #5353531a 100%)` | ✓ 62 |
| gradient/accent | `--am-gradient-accent` | `linear-gradient(180deg, #7e7e7e66 0%, #55ffaa66 100%), linear-gradient(#ffffff14, #ffffff14)` | ✓ 110 |
| Gradient/text | `--am-gradient-text` | `linear-gradient(90deg, #b9b9b9 0%, #ffffff 39%, #b9b9b9 100%)` | ✓ 25 |
| gradient/border | `--am-gradient-border` | `linear-gradient(91deg, #ffffff54 0%, #fff2664d 22%, #80ffc882 81%, #ffffff1a 100%)` | ✓ 25 |

## Điểm cần lưu ý trong tệp Figma

- **Tên giữ đúng như Figma, kể cả chỗ sai chính tả**, để tra hai bên khớp nhau: `alpha-ligth-*` (light), `state/infor` (info), `primry/*` (primary), `dropshadown/icon` và `intershadown/bottom sheet` (drop shadow, inner shadow).
- **3 biến màu đã xoá vẫn đang gắn trên màn:** `text & icon/primary/secondary` (trắng 66%, 100 màn, nhiều nhất ở nhóm Measure và Map), `text & icon/brand/strong` (20 màn) và `stroke/glass/second` (4 màn). Biến `text & icon/primary/inverse` cũng đã xoá. Repo này không đưa các biến đã xoá vào, nên cần gắn lại các lớp đó sang biến còn dùng.
- **Một số style đã xoá vẫn đang dùng:** `token/16px/button` (24 lớp), `token/15px/unit` (10 lớp), `LM/Glass Pill` (37 lớp), `LM/Glow Accent` (19 lớp), `LM/Glass Panel` (1 lớp). Repo không đưa vào.
- **Tên style `metric/44px/*` nhưng cỡ chữ thật là 40px** (dòng 52px).
- **Độ mờ trong màu pha lấy từ thư viện ngoài:** các token như `surface/neutral/alpha-dark-md` là màu gốc × biến `opacity/40%` của một thư viện khác, không nằm trong tệp. Giá trị trong repo là giá trị đã tính.
- **`dropshadown/icon` gắn màu vào biến của thư viện ngoài**, không phải `brand/400` của tệp, dù cùng giá trị `#5fca95`.
- **`surface/state/warning` chưa gắn lớp nào**, trong khi `surface/state/error` có. Trạng thái thành công dùng `brand/400`, không dùng dải `green/*`, nên cả dải `green/*` và `blue/*` trong palette chưa được dùng.
- **Biến `font-style/*` là chữ** ("Medium", "SemiBold"), repo đổi sang số (500, 600). Các kiểu chữ trong tệp gắn font-style vào biến của thư viện ngoài, nên `font-style/light` và `font-style/semibold` của tệp không có lớp nào dùng.
- **Hiệu ứng Glass** (`Glass/primary`, `glass/chip`) là kiểu Liquid Glass mới của Figma, có khúc xạ và ánh phản chiếu. CSS không làm được phần đó, nên class chỉ giữ blur nền và viền sáng. Thông số gốc nằm ở `$extensions.figmaGlass`.
- **Còn các bộ biến cũ đã xoá vẫn nằm trong tệp:** `Primitives`, `Color` (mode Dark) và `Typography`, cùng nhiều bộ biến thư viện rỗng. Repo này không đưa vào.
- Kiểu chữ SF Pro (bàn phím, thanh trạng thái iOS) và `body/17px/semibold.ag` (Plus Jakarta Sans) đến từ thư viện ngoài nên không đưa vào. Style lưới `grid/ios`, `Container/16px` và gradient `gradient/gray` chưa gắn vào lớp nào nên cũng không đưa vào.
