<div align="center">

<img src="assets/hero.svg" alt="IMOL2o — Skill dựng website đỉnh cao 2026" width="100%" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2600&pause=700&color=A78BFA&center=true&vCenter=true&width=760&height=56&lines=The+2026+high-end+web+design+skill;Aurora+UI+%C2%B7+OKLCH+%C2%B7+WebGPU+%C2%B7+Motion;Awwwards-ready%2C+not+AI+slop" alt="typing tagline" />

<br/>
<br/>

<img src="https://img.shields.io/badge/edition-2026-8b5cf6?style=for-the-badge" />
<img src="https://img.shields.io/badge/style-awwwards--ready-06b6d4?style=for-the-badge" />
<img src="https://img.shields.io/badge/color-OKLCH-f472b6?style=for-the-badge" />
<img src="https://img.shields.io/badge/3D-WebGPU-22d3ee?style=for-the-badge" />
<img src="https://img.shields.io/badge/Claude_Code-skill-a78bfa?style=for-the-badge" />
<img src="https://img.shields.io/badge/license-MIT-2dd4bf?style=for-the-badge" />

</div>

---

> **IMOL2o** là một **skill cho Claude Code** — bộ kỹ năng dựng website **đỉnh cao, đẹp chuẩn 2026**,
> chắt lọc từ 5 nhánh nghiên cứu đa nguồn: thẩm mỹ thị giác, stack frontend, cinematic 3D/WebGL,
> motion/micro-interaction, và quy trình AI. Bản chất là **checklist quyết định + 5 file tham chiếu**
> để bất kỳ ai (hoặc agent) cũng ra được một site "click vào là wow" mà vẫn nhanh, sạch, accessible.

## ✨ Vì sao tồn tại

Web "đẹp đỉnh" 2026 **không phải** nhồi 20 hiệu ứng. Nó đứng trên 4 trụ:

1. **Nền tảng đúng** — OKLCH · Tailwind v4 · variable fonts · native CSS hiện đại.
2. **Một "signature moment" duy nhất** — thường là 3D/WebGL hoặc một scroll-reveal đắt giá.
3. **Motion tiết chế, đúng physics** — Lenis + GSAP, easing thật, chỉ `transform`+`opacity`.
4. **Quy trình AI có grounding** — design tokens + reference thật, để thoát "AI slop".

> 💡 Sự thật ít người nói: site đoạt giải **trượt vì usability + performance, không phải thiếu sáng tạo**.
> Tiêu chí Awwwards — Design 40% · **Usability 30%** · Creativity 20% · Content 10%.

## 🧭 Chọn stack theo kịch bản (2026)

| Kịch bản | Stack đề xuất | Vì sao |
|---|---|---|
| Landing / portfolio siêu đẹp, SEO | **Astro** + Tailwind v4 + View Transitions | Zero-JS → LCP/INP/SEO top |
| Web app phức tạp (React) | **Next.js 16** App Router/RSC + shadcn/ui | Hệ sinh thái lớn nhất |
| Web app ưu tiên nhẹ JS | **SvelteKit 2** + Vite + Tailwind v4 | Ship ít JS hơn Next 30–50% |
| Cinematic 3D hero / awwwards | Three.js + R3F + **TSL/WebGPU** + Lenis + GSAP | Thứ phân biệt site giải |
| Solo dev làm nhanh | SvelteKit / Astro + shadcn + **Biome** + Bun | Ít boilerplate |

## ✅ Checklist "đẹp đỉnh" (rút gọn)

**Nên:** OKLCH · dark near-black tinted `#09090b` · variable fonts (tránh Inter/Poppins fatigue) ·
bento grid (Subgrid) · big/kinetic typography · 1 aurora glow nhẹ · chỉ animate `transform`+`opacity` ·
easing custom · `Lenis`+`GSAP` · View Transitions · `prefers-reduced-motion`.

**Tránh:** glassmorphism toàn trang (fail contrast) · parallax nặng mobile (hỏng CWV) ·
brutalism/maximalism cho fintech/health/B2B · lorem ipsum · `box-shadow`/`blur` lớn animate liên tục.

## 📚 Nội dung skill

| File | Nội dung |
|---|---|
| [`SKILL.md`](SKILL.md) | Entry point — checklist quyết định, quy trình chuẩn |
| [`references/visual-design-2026.md`](references/visual-design-2026.md) | 12 xu hướng thẩm mỹ, palette, font, "đẳng cấp" là gì |
| [`references/frontend-stack-2026.md`](references/frontend-stack-2026.md) | Framework / CSS / tooling, version, cái gì đang chết |
| [`references/cinematic-3d.md`](references/cinematic-3d.md) | Three.js/R3F/TSL/WebGPU, bẫy thực chiến, lộ trình học |
| [`references/motion-interaction.md`](references/motion-interaction.md) | Scroll anim, micro-interaction, page transition |
| [`references/ai-workflow.md`](references/ai-workflow.md) | v0/Claude/shadcn, chống generic, assets, quy trình solo |

## ⚡ Cài như một Claude Code skill

```bash
# Clone thẳng vào thư mục skill cá nhân (dùng được ở mọi project)
git clone https://github.com/xomno01/IMOL2o.git ~/.claude/skills/IMOL2o
```

Sau đó trong Claude Code gõ `/IMOL2o`, hoặc chỉ cần nói *"làm web cho đẹp / sang / awwwards-style"* —
skill tự kích hoạt nhờ trigger phrases trong `description`.

## ⚠️ Lưu ý độ tin cậy

- Version package (Next 16.x, Astro 7.x, Tailwind 4.3.x, Vite 8.x…) là **mốc 06/2026** → verify lại bằng `npm view <pkg> version`.
- Browser support (scroll-driven CSS, cross-doc View Transitions) đổi theo tháng → check [caniuse](https://caniuse.com).
- Số liệu engagement kiểu "+30% time-on-page" từ blog agency, chưa có study độc lập.

<div align="center">
<br/>
<sub>Bản README này được dựng bằng <b>chính skill IMOL2o</b> — aurora OKLCH · big type phát sáng · animation lặp liên tục &amp; ngẫu nhiên (SMIL).</sub>
<br/>
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=20,12,24,30&height=110&section=footer" width="100%" alt="" />
</div>
