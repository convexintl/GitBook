---
description: >-
  A guided walkthrough that takes you from an empty workspace to a configured,
  deployed project.
icon: compass
---

[![CONVEX International · Halle S.15](https://convexintl.github.io/assets/readme-banner.svg)](https://convexintl.github.io/)

![CONVEX: International](https://img.shields.io/badge/CONVEX-International-F5B301?style=for-the-badge&labelColor=23282D) ![раздел: GitBook шаблон](https://img.shields.io/badge/%D1%80%D0%B0%D0%B7%D0%B4%D0%B5%D0%BB-GitBook%20%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-2F353B?style=for-the-badge&labelColor=F5B301) ![статус: Template](https://img.shields.io/badge/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-Template-6B7280?style=for-the-badge&labelColor=23282D) ![язык: EN](https://img.shields.io/badge/%D1%8F%D0%B7%D1%8B%D0%BA-EN-D99A00?style=for-the-badge&labelColor=23282D) [![BrandKit: Halle S.15](https://img.shields.io/badge/BrandKit-Halle%20S.15-F5B301?style=for-the-badge&labelColor=23282D)](https://convexintl.gitbook.io/halle-s.15/brandkit)

| 🌐 Developer | 🪞 GitLab Pages | 📚 GitBook | 🎨 BrandKit | 🐙 GitHub |
|:---:|:---:|:---:|:---:|:---:|
| [PLC · CPU · IP](https://convexintl.github.io/) | [зеркало сайта](https://convexintl.gitlab.io/) | [инструкции](https://convexintl.gitbook.io/halle-s.15/) | [логотипы и цвета](https://convexintl.gitbook.io/halle-s.15/brandkit) | [convexintl](https://github.com/convexintl) |

![Разделитель CONVEX International](https://convexintl.github.io/assets/readme-divider.svg)

# 🚀 Your first project

This walkthrough goes deeper than the [Quickstart](/broken/pages/d8dde992c3b506ec2b54b125e6aef8f498f18ed3). By the end, you'll have a real project with environment variables, a custom build, and a preview deployment workflow.

{% hint style="info" %}
We'll use a generic web project for this tutorial. The same pattern works for static sites, APIs, and worker services.
{% endhint %}

## 1. Plan your project structure

Before clicking anything, decide how you want to organise your work:

| You have…                  | Use…                                       |
| -------------------------- | ------------------------------------------ |
| One app, one team          | A single project in your default workspace |
| Several related apps       | A workspace with one project per app       |
| Multiple unrelated clients | A separate workspace per client            |

Most people start with the middle option. You can always restructure later.

## 2. Create the project

{% stepper %}
{% step %}
#### From the workspace dashboard

Click **New project**. You'll see three creation options.

{% tabs %}
{% tab title="From a repo" %}
Connect your version control provider and select a repository. The platform detects your framework and pre-fills sensible defaults.
{% endtab %}

{% tab title="From a template" %}
Pick a starting template — blog, dashboard, API, etc. — and the platform creates a new repository for you.
{% endtab %}

{% tab title="Empty project" %}
Skip both and create an empty project. Useful when you want to wire up a custom CLI workflow.
{% endtab %}
{% endtabs %}
{% endstep %}

{% step %}
#### Name and configure

Give your project a name and choose its visibility.

* **Public** — anyone with the URL can view the deployed site
* **Private** — only invited members can access it
* **Password-protected** — anyone with the URL and password can view it
{% endstep %}

{% step %}
#### Set environment variables

If your project needs API keys, database URLs, or other secrets, add them under **Project settings → Environment**.

```bash
DATABASE_URL=postgres://...
API_TOKEN=...
```

{% hint style="warning" %}
Never commit secrets to your repository. Use environment variables for anything sensitive.
{% endhint %}
{% endstep %}
{% endstepper %}

## 3. Customise your build

The platform auto-detects most frameworks, but you can override the defaults in your project's `platform.yaml`:

```yaml
build:
  command: npm run build
  output: dist/
  node: 20
  install: npm ci

deploy:
  framework: auto
  routes:
    - source: /api/*
      destination: /api/[...path].js
```

Common overrides:

* **`build.command`** — the script that produces your output
* **`build.output`** — the folder containing your built files
* **`build.node`** — the Node.js version to use
* **`deploy.routes`** — custom routing rules

## 4. Set up preview deploys

Preview deploys give every branch and pull request its own live URL. They're enabled by default, but you can fine-tune the behaviour:

```yaml
preview:
  enabled: true
  branches:
    include: ["**"]
    exclude: ["release/*"]
  comments: true
```

When `comments: true`, the platform posts a comment on each pull request with the preview URL.

## 5. Deploy

Push to your main branch (or click **Deploy** manually). The platform will:

1. Clone your repository
2. Install dependencies
3. Run your build command
4. Upload the output
5. Promote to your live URL

{% hint style="success" %}
You'll get a notification when the build completes — by email, Slack, or whatever you configured under [automations.md](../guides/automations.md "mention").
{% endhint %}

## Sample project

If you'd like to skip ahead and see a fully configured project, download our sample:

{% embed url="https://github.com/GitbookIO/gitbook-templates" %}

## Where to go next

Now that you have a working project, you can check out:

{% content-ref url="../guides/custom-domains.md" %}
[custom-domains.md](../guides/custom-domains.md)
{% endcontent-ref %}

{% content-ref url="../guides/automations.md" %}
[automations.md](../guides/automations.md)
{% endcontent-ref %}

{% content-ref url="../core-concepts/permissions.md" %}
[permissions.md](../core-concepts/permissions.md)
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
