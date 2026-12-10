# Websites using WordPress: dataset and free sample

A list of **more than 6 million websites that run WordPress**, with the theme, plugins, WordPress version, language, server and hosting detected on each one. New sites are added every hour.

This repository holds a free 200-row sample ([`sample.csv`](sample.csv)) and the column reference. The full dataset and every filtered list live at **[wpsets.com](https://wpsets.com)**.

[![Websites using WordPress, by WPSets](https://wpsets.com/og.png)](https://wpsets.com)

## Browse the data

Every list can be browsed free on the site, ordered by traffic rank.

| List | Examples |
|---|---|
| [By plugin](https://wpsets.com/plugins) | [WooCommerce](https://wpsets.com/plugins/woocommerce), [Elementor](https://wpsets.com/plugins/elementor), [Yoast SEO](https://wpsets.com/plugins/wordpress-seo), [Contact Form 7](https://wpsets.com/plugins/contact-form-7) |
| [By theme](https://wpsets.com/themes) | [Divi](https://wpsets.com/themes/divi), [Astra](https://wpsets.com/themes/astra), [Hello Elementor](https://wpsets.com/themes/hello-elementor), [Avada](https://wpsets.com/themes/avada) |
| [By WordPress version](https://wpsets.com/versions) | Which sites run which release, including outdated ones |
| [By country domain](https://wpsets.com/tlds) | [.de](https://wpsets.com/tlds/de), [.fr](https://wpsets.com/tlds/fr), [.uk](https://wpsets.com/tlds/uk), [.jp](https://wpsets.com/tlds/jp) |
| [By language](https://wpsets.com/languages) | The language each site declares |
| [By hosting](https://wpsets.com/hosting) | WP Engine, Kinsta, Flywheel, WordPress.com |
| [By web server](https://wpsets.com/web-servers) | nginx, Apache, Cloudflare, LiteSpeed |
| [Newly found sites](https://wpsets.com/new) | WordPress sites first detected in the last days |

You can also look up a single site, for example [wpsets.com/site/creativecommons.org](https://wpsets.com/site/creativecommons.org), and see the evidence behind the detection.

## What the data shows

From the [statistics page](https://wpsets.com/statistics), December 2026:

- About **36%** of detected WordPress sites run Yoast SEO, making it the most common plugin.
- About **21%** use Elementor and about **20%** use Contact Form 7.
- About **9%** run WooCommerce.
- Roughly half are on a `.com` domain; `.org` and `.de` follow.

These are shares of the sites in this dataset, counted from each site's homepage. A plugin that leaves no trace on the homepage is not counted, so real usage is higher.

## Columns

One row per website, UTF-8 CSV with a header row.

| Column | Meaning |
|---|---|
| `domain` | The website's domain name |
| `rank` | Global traffic rank (lower is bigger); empty for newly found sites |
| `wp_version` | WordPress version, when the site reveals it |
| `themes` | Active theme and parent theme, separated by `;` |
| `plugins` | Plugins detected on the homepage, separated by `;` |
| `title` | Homepage title |
| `language` | Language declared by the site, for example `en-us` |
| `url` | Final homepage URL after redirects |
| `server` | Web server or CDN header |
| `hosting` | Managed host, when identifiable |
| `tld` | Domain ending, for example `com` or `de` |
| `confidence` | `high` or `medium`, from the detection score |
| `first_seen` | Date WordPress was first detected on the site |
| `last_checked` | Date of the most recent check |

The data contains no email addresses, phone numbers or other contact details.

## Try the sample

```python
import pandas as pd

df = pd.read_csv("sample.csv")
plugins = df["plugins"].dropna().str.split(";").explode()
print(plugins.value_counts().head(10))
```

Every list on the site has its own free 200-row sample, with the same columns:

```
https://wpsets.com/sample/all.csv
https://wpsets.com/sample/plugins/woocommerce.csv
https://wpsets.com/sample/themes/divi.csv
https://wpsets.com/sample/tlds/de.csv
```

## How WordPress is detected

Each site's homepage is fetched once and scored on several independent signals, such as `wp-content` and `wp-includes` paths, the REST API link, the generator tag and plugin fingerprints. A site is only listed when the combined score passes a threshold, so one stray signal is not enough. The crawler identifies itself as `WPSetsBot`.

Full details: [methodology](https://wpsets.com/methodology). Guide: [how to tell if a website uses WordPress](https://wpsets.com/guides/how-to-tell-if-a-website-uses-wordpress).

## What people use it for

- **Plugin and theme vendors:** find sites running a competitor or a complementary product.
- **Agencies and freelancers:** build lead lists by country, stack or outdated WordPress version.
- **Hosting companies:** see which sites sit on which host.
- **Researchers and writers:** cite usage figures with a documented method.

## Get the full data

| Dataset | Price (one-time) |
|---|---|
| Any single list (one plugin, theme, country, version, host) | $19 to $299, by number of rows |
| All websites using WordPress | $499 |

CSV download, paid with PayPal, with fresh re-downloads for 30 days. See [pricing](https://wpsets.com/pricing).

## Remove your site

If you own a listed website and want it left out, use the [removal page](https://wpsets.com/remove). Details about the crawler are on the [bot page](https://wpsets.com/bot).

## Licence

`sample.csv` is free to use for evaluation and research, with a link back to [wpsets.com](https://wpsets.com). Purchased datasets are covered by the [terms](https://wpsets.com/terms).

Questions: hello@wpsets.com
