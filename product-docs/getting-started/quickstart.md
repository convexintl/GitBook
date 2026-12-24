---
description: Go from sign-up to your first deploy in under five minutes.
icon: bolt
---

[![CONVEX International · Halle S.15](https://convexintl.github.io/assets/readme-banner.svg)](https://convexintl.github.io/)

![CONVEX: International](https://img.shields.io/badge/CONVEX-International-F5B301?style=for-the-badge&labelColor=23282D) ![раздел: GitBook шаблон](https://img.shields.io/badge/%D1%80%D0%B0%D0%B7%D0%B4%D0%B5%D0%BB-GitBook%20%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-2F353B?style=for-the-badge&labelColor=F5B301) ![статус: Template](https://img.shields.io/badge/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-Template-6B7280?style=for-the-badge&labelColor=23282D) ![язык: EN](https://img.shields.io/badge/%D1%8F%D0%B7%D1%8B%D0%BA-EN-D99A00?style=for-the-badge&labelColor=23282D) [![BrandKit: Halle S.15](https://img.shields.io/badge/BrandKit-Halle%20S.15-F5B301?style=for-the-badge&labelColor=23282D)](https://convexintl.gitbook.io/halle-s.15/brandkit)

| 🌐 Developer | 🪞 GitLab Pages | 📚 GitBook | 🎨 BrandKit | 🐙 GitHub |
|:---:|:---:|:---:|:---:|:---:|
| [PLC · CPU · IP](https://convexintl.github.io/) | [зеркало сайта](https://convexintl.gitlab.io/) | [инструкции](https://convexintl.gitbook.io/halle-s.15/) | [логотипы и цвета](https://convexintl.gitbook.io/halle-s.15/brandkit) | [convexintl](https://github.com/convexintl) |

![Разделитель CONVEX International](https://convexintl.github.io/assets/readme-divider.svg)

# 🚀 Quickstart

This quickstart gets you to your first deploy as fast as possible. We'll skip most of the configuration — you can refine things later once you have something running.

{% hint style="success" %}
**Estimated time: 5 minutes.** All you need is an account and a project to deploy.
{% endhint %}

## Steps

{% stepper %}
{% step %}
#### Create your workspace

Sign in and create a new workspace. The workspace name appears in URLs and email notifications, so pick something recognisable.

```
yourcompany
```
{% endstep %}

{% step %}
#### Connect a source

Link a repository from your version control provider, or upload a project directly.

{% tabs %}
{% tab title="Repository" %}
Click **Connect repository**, authenticate with your provider, and select the repository to import. The platform will detect your framework automatically.
{% endtab %}

{% tab title="Upload" %}
Drag and drop a project folder, or use the CLI:

```bash
platform deploy ./my-project
```
{% endtab %}

{% tab title="Template" %}
Browse the template gallery and click **Use template**. A new project will be created from the template in your workspace.
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
#### Configure your build

Most projects work with the auto-detected settings. If yours doesn't, override them in **Project settings → Build**.

```yaml
build:
  command: npm run build
  output: dist/
  node: 20
```
{% endstep %}

{% step %}
#### Deploy

Hit **Deploy**. Your project will build and go live at a generated subdomain. You can promote it to production or add a custom domain at any time.

{% hint style="info" %}
First builds typically take 1–3 minutes. Subsequent builds are faster because dependencies are cached.
{% endhint %}
{% endstep %}
{% endstepper %}

## What's next?

You've shipped something — now make it yours.

{% content-ref url="../guides/custom-domains.md" %}
[custom-domains.md](../guides/custom-domains.md)
{% endcontent-ref %}

{% content-ref url="../core-concepts/permissions.md" %}
[permissions.md](../core-concepts/permissions.md)
{% endcontent-ref %}

{% content-ref url="../guides/automations.md" %}
[automations.md](../guides/automations.md)
{% endcontent-ref %}

![Разделитель CONVEX International](https://convexintl.github.io/assets/readme-divider.svg)

<details>
<summary><b>🎨 Палитра BrandKit — CONVEX International</b></summary>

![графит](https://img.shields.io/badge/графит-%232F353B-2F353B?style=for-the-badge) ![тёмный](https://img.shields.io/badge/тёмный-%2323282D-23282D?style=for-the-badge) ![жёлтый](https://img.shields.io/badge/жёлтый-%23F5B301-F5B301?style=for-the-badge&labelColor=23282D) ![тёмно-жёлтый](https://img.shields.io/badge/тёмно--жёлтый-%23D99A00-D99A00?style=for-the-badge&labelColor=23282D) ![серый](https://img.shields.io/badge/серый-%236B7280-6B7280?style=for-the-badge)

Графит `#2F353B` · тёмный `#23282D` · жёлтый `#F5B301` · тёмно-жёлтый `#D99A00` · серый `#6B7280`. Шрифт **Noto Sans**, действующий логотип — жёлтый колос: [BrandKit в GitBook](https://convexintl.gitbook.io/halle-s.15/brandkit).

</details>

**CONVEX International · Halle S.15**

[Developer](https://convexintl.github.io/) · [GitLab Pages](https://convexintl.gitlab.io/) · [GitBook](https://convexintl.gitbook.io/halle-s.15/) · [BrandKit](https://convexintl.gitbook.io/halle-s.15/brandkit) · [GitHub](https://github.com/convexintl)

*Электромонтаж · шкафы управления · PLC / SPS · Rittal · Siemens · Schneider Electric · Phoenix Contact · Würth*
