# Hi, I'm Andrew Derek 👋

I maintain **[CoursesWyn.com](https://courseswyn.com)** — a verified Udemy coupon directory, exam-voucher resource, and course-review publication. Built from our own catalogue: a verified deal feed, five exam-voucher pages, and in-depth course guides, checked and refreshed daily. Live counts are on the site itself.

- 🌐 Site: [courseswyn.com](https://courseswyn.com)
- 📖 About: [courseswyn.com/about](https://courseswyn.com/about)
- ✅ How we test coupons: [courseswyn.com/how-we-test-and-verify-udemy-coupons](https://courseswyn.com/how-we-test-and-verify-udemy-coupons)
- ✉️ Corrections: [courseswyn.com/contact](https://courseswyn.com/contact)
- 💻 Code: [Coutons/courseswyn-astro](https://github.com/Coutons/courseswyn-astro)

---

## What's in CoursesWyn

### 🎟️ Verified Udemy coupons

| Metric | Value |
| --- | --- |
| Deals in catalogue | See the [live counter](https://courseswyn.com/udemy-coupon-code) |
| Categories & topics | Browse [categories](https://courseswyn.com/categories) and [topics](https://courseswyn.com/topics) |
| Instructor profiles | See the [instructor leaderboard](https://courseswyn.com/instructors) |
| Verification | Codes tested before publishing; expired deals purged within 4 hours |

- [All coupon codes](https://courseswyn.com/udemy-coupon-code) — searchable, filterable, paginated
- [Today's new deals](https://courseswyn.com/udemy-coupons-today)
- [Popular deals](https://courseswyn.com/popular)
- [Browse by category](https://courseswyn.com/categories) · [Browse by topic](https://courseswyn.com/topics) · [Instructors](https://courseswyn.com/instructors)

### 🎓 Exam voucher guides

Five dedicated voucher pages covering CompTIA, AWS, Microsoft and Linux Foundation exams:

| Provider | Page |
| --- | --- |
| CompTIA | [CompTIA exam vouchers](https://courseswyn.com/udemy-comptia-exam-vouchers/) |
| AWS | [AWS exam vouchers](https://courseswyn.com/udemy-aws-exam-vouchers/) |
| Microsoft | [Microsoft exam vouchers](https://courseswyn.com/udemy-microsoft-exam-vouchers/) |
| Linux Foundation | [Linux exam vouchers](https://courseswyn.com/udemy-linux-exam-vouchers/) |
| All providers | [Certification voucher hub](https://courseswyn.com/udemy-certification-vouchers/) |

Each page covers pricing, reseller vs second-chance vouchers, discount routes, redemption steps, and FAQs — plus links to the matching prep courses.

### 📚 Course reviews & buying guides

Long-form guides, each built from live catalogue data — ratings, enrolments, lesson hours and coupon prices — with exam facts cross-checked against official sources such as Microsoft Learn and CompTIA. See the [live article count](https://courseswyn.com/blog).

| Topic | Guide |
| --- | --- |
| Power BI / PL-300 | [Best Power BI Course on Udemy](https://courseswyn.com/blog/best-power-bi-course-on-udemy/) |
| CompTIA Security+ | [Security+ SY0-801 guide](https://courseswyn.com/blog/comptia-security-plus-certification-guide/) |
| AWS certification | [Best AWS Certification Courses](https://courseswyn.com/blog/best-aws-certification-courses-2026/) |
| Data science | [Best Data Science Courses](https://courseswyn.com/blog/best-data-science-courses-udemy/) |
| SQL | [Best SQL Courses](https://courseswyn.com/blog/best-sql-courses-2026/) |
| Excel | [Best Excel Courses](https://courseswyn.com/blog/best-excel-courses-on-udemy/) |
| AI engineering | [Best AI Engineer Courses](https://courseswyn.com/blog/best-ai-engineer-courses-udemy-2026/) |

[See all guides →](https://courseswyn.com/blog)

### 🧭 How-to, policy & comparison pages

- [Udemy coupons guide](https://courseswyn.com/udemy-coupons-guide)
- [How to redeem a coupon](https://courseswyn.com/how-to-redeem-coupon)
- [How we verify coupons](https://courseswyn.com/how-we-test-and-verify-udemy-coupons)
- [FAQ](https://courseswyn.com/faq) · [Affiliate disclosure](https://courseswyn.com/affiliate-disclosure)
- [Platform comparisons](https://courseswyn.com/platforms) — Udemy vs Coursera, Pluralsight, Skillshare, LinkedIn Learning and more
- [Instant search](https://courseswyn.com/search) · [HTML sitemap](https://courseswyn.com/sitemap) · [RSS](https://courseswyn.com/rss.xml)

---

## How I work

- **Verify, don't aggregate blindly.** Every code is tested before it goes live; dead codes are removed on a rolling cycle.
- **Use our own numbers.** Ratings, enrolments, durations and prices come from the catalogue and render live on the pages — not from memory or a competitor's list.
- **Check primary sources.** Exam dates, domain weights and pass scores are read from Microsoft Learn, CompTIA and similar official pages.
- **Show the work.** Every guide has a "How we checked" section with a dated last-checked line and a link to the verification method.
- **Accept corrections.** Errors are fixed through [courseswyn.com/contact](https://courseswyn.com/contact).

---

## Stack

![Astro](https://img.shields.io/badge/Astro_7-FF5D01?logo=astro) ![React](https://img.shields.io/badge/React_19-61DAFB?logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript) ![Schema.org](https://img.shields.io/badge/Schema.org-LD%2BJSON-0F9D58) ![sharp](https://img.shields.io/badge/sharp-OG_images-8A2BE2)

- Static-first Astro build with React islands, MDX content collection, and Fuse.js client-side search.
- Thousands of generated pages from `src/data/coupons.json`, plus voucher, category, topic, instructor and blog routes.
- Generated OG cards (1200×630 + 600px variants) via the local `scripts/generate-og.mjs` tool.
- Structured data (`Organization`, `ItemList`, `FAQPage`, `BreadcrumbList`) on every relevant page.
- Deployment via GitHub Actions on push to `main`.

Featured in the [Official Astro Showcase](https://courseswyn.com/blog/astro-showcase-courseswyn/).

---

**Note:** the CoursesWyn codebase is proprietary, not open source. It is public for viewing and transparency only — see [LICENSE](https://github.com/Coutons/courseswyn-astro/blob/main/LICENSE).
