---
layout: page
title: "Bug bounty"
permalink: /bug-bounty/
image: "/assets/img/og-image.png"
featured_writeups:
  - collection: posts
    slug: android-reddit-cache
  - collection: posts
    slug: security-txt-on-czech-web
  - collection: talks
    slug: hacking-pharmacy
  - collection: talks
    slug: ssrf-adventures
  - collection: talks
    slug: hacking-cruise-ship
---

20+ years of hands-on ethical hacking experience. Mostly responsible disclosure.

Over the years, I've worked with fast-growing startups and established companies across the Czech Republic, Europe, and the United States. Through penetration testing, audits, and bug bounty, I've identified thousands of security issues and helped protect systems used by millions of people worldwide.

## CVEs

* [CVE-2026-135804](https://nvd.nist.gov/vuln/detail/CVE-2026-135804) / 7.5 High .. ./ Vendor: Symfony ../ Product: Symfony
* [CVE-2021-44223](https://nvd.nist.gov/vuln/detail/CVE-2021-44223) ./ 9.8 Critical / Vendor: WordPress / Product: WordPress
* [CVE-2020-26297](https://nvd.nist.gov/vuln/detail/CVE-2020-26297) ./ 6.1 Medium ../ Vendor: Rust-lang / Product: mdBook

<hr>
<br>

## HackerOne & Bugcrowd

* [HackerOne profile](https://hackerone.com/vavkamil){:target="_blank"} / [Bugcrowd profile](https://bugcrowd.com/vavkamil){:target="_blank"}

#### Disclosed reports

* [Automattic](https://hackerone.com/reports/550937){:target="_blank"} / [Node.js](https://hackerone.com/reports/550937){:target="_blank"} / [Kubernetes](https://hackerone.com/reports/1073514){:target="_blank"} / [Traffic Factory](https://hackerone.com/reports/1364851){:target="_blank"} / [mdBook](https://blog.rust-lang.org/2021/01/04/mdbook-security-advisory/){:target="_blank"}<br>[WP GDPR Compliance](https://wpscan.com/vulnerability/69655879-9fd5-49a3-96ce-81e43b8d8438/){:target="_blank"} / [All-in-One WP Migration](https://wpscan.com/vulnerability/ef4734a3-f12c-49ef-a49b-f00bd4a21ed9/){:target="_blank"}
<hr>
<br>

## Responsible Disclosure Higlights

Some of the companies I've helped include:

<style>
    a {
        text-decoration: none;
    }
    #main>.inner>section {
        padding: 3em 0 4em 0;
    }

    .logo-card {
        display: flex;
        align-items: center;
        justify-content: center;

        height: 20px;
        width: 60px;
        padding: 10px;
        margin: 2px;

        background: #fff;
        border-radius: 6px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        transition: transform 0.15s ease, box-shadow 0.15s ease;
        /*
        filter: grayscale(100%);
        transition: transform 0.3s,
        filter 0.3s;
        */
    }

    .logo-card img {
        max-width: 100%;
        max-height: 100%;
        object-fit: contain;

    }

    .logo-card:hover {
        transform: translateY(-2px);
        box-shadow: 0 8px 18px rgba(0, 0, 0, 0.12);
        filter: none;
        transform: scale(1.05) rotate(3deg);
    }

    .row {
    	display:flex;
    	flex-wrap: wrap;
    	box-sizing: border-box;
    	align-items: stretch;
    	margin-top: -0.75em;
    	margin-left: -0.75em;
    }

    .logo-row-break {
        flex-basis: 100%;
        height: 0;
    }

    td {
        border-bottom: 1px dotted rgba(124, 255, 0, 0.2);
    }
</style>


<div class="row">
    <div class="logo-card" title="spotify.com">
        <img src="/assets/img/logos/spotify_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="sony.com">
        <img src="/assets/img/logos/sony_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="tesla.com">
        <img src="/assets/img/logos/tesla_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="starbucks.com">
        <img src="/assets/img/logos/starbucks_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="nivea.com">
        <img src="/assets/img/logos/nivea_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="ford.com">
        <img src="/assets/img/logos/ford_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="mars.com">
        <img src="/assets/img/logos/mars_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="lastpass.com">
        <img src="/assets/img/logos/lastpass_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="pinterest.com">
        <img src="/assets/img/logos/pinterest_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="bugcrowd.com">
        <img src="/assets/img/logos/bugcrowd_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="nodejs.org">
        <img src="/assets/img/logos/nodejs_org.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="kubernetes.io">
        <img src="/assets/img/logos/kubernetes_io.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="cloudflare.com">
        <img src="/assets/img/logos/cloudflare_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="atlassian.com">
        <img src="/assets/img/logos/atlassian_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="wordpress.org">
        <img src="/assets/img/logos/wordpress_org.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="automattic.com">
        <img src="/assets/img/logos/automattic_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="marshall.com">
        <img src="/assets/img/logos/marshall_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="protonmail.com">
        <img src="/assets/img/logos/protonmail_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="evernote.com">
        <img src="/assets/img/logos/evernote_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="fitbit.com">
        <img src="/assets/img/logos/fitbit_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="logitech.com">
        <img src="/assets/img/logos/logitech_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="philips-hue.com">
        <img src="/assets/img/logos/philips-hue_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="quora.com">
        <img src="/assets/img/logos/quora_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="recordedfuture.com">
        <img src="/assets/img/logos/recordedfuture_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="upc.cz">
        <img src="/assets/img/logos/vodafone_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="t-mobile.cz">
        <img src="/assets/img/logos/tmobile_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="o2.cz">
        <img src="/assets/img/logos/o2_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="seznam.cz">
        <img src="/assets/img/logos/seznam_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="alza.cz">
        <img src="/assets/img/logos/alza_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="kiwi.com">
        <img src="/assets/img/logos/kiwi_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="notino.cz">
        <img src="/assets/img/logos/notino_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="rohlik.cz">
        <img src="/assets/img/logos/rohlik_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="damejidlo.cz">
        <img src="/assets/img/logos/foodora_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="drmax.cz">
        <img src="/assets/img/logos/drmax_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="csfd.cz">
        <img src="/assets/img/logos/csfd_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="mall.cz">
        <img src="/assets/img/logos/mall_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="airbank.cz">
        <img src="/assets/img/logos/airbank_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="nic.cz">
        <img src="/assets/img/logos/nic_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="cd.cz">
        <img src="/assets/img/logos/cd_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="idos.cz">
        <img src="/assets/img/logos/idos_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="pirati.cz">
        <img src="/assets/img/logos/pirati_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="heureka.cz">
        <img src="/assets/img/logos/heureka_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="gopay.com">
        <img src="/assets/img/logos/gopay_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="zive.cz">
        <img src="/assets/img/logos/zive_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="prospanek.cz">
        <img src="/assets/img/logos/prospanek_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="sportega.cz">
        <img src="/assets/img/logos/sportega_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="tsbohemia.cz">
        <img src="/assets/img/logos/tsbohemia.cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="tele3.cz">
        <img src="/assets/img/logos/tele3_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="rust-lang.org">
        <img src="/assets/img/logos/rustlang_org.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="trezor.io">
        <img src="/assets/img/logos/trezor_io.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="apify.com">
        <img src="/assets/img/logos/apify_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="deepnote.com">
        <img src="/assets/img/logos/deepnote_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="liferay.com">
        <img src="/assets/img/logos/liferay_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="whalebone.io">
        <img src="/assets/img/logos/whalebone_io.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="active24.cz">
        <img src="/assets/img/logos/active24_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="subreg.cz">
        <img src="/assets/img/logos/subreg_cz.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="printful.com">
        <img src="/assets/img/logos/printful_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="printify.com">
        <img src="/assets/img/logos/printify_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="costacruises.com">
        <img src="/assets/img/logos/costacruises_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-card" title="smartsheet.com">
        <img src="/assets/img/logos/smartsheet_com.png" width="" height="" alt="" />
    </div>
    <div class="logo-row-break" aria-hidden="true"></div>
    <div class="logo-card" title="reddit.com">
        <img src="/assets/img/logos/reddit_com.svg" alt="Reddit" />
    </div>
    <div class="logo-card" title="symfony.com">
        <img src="/assets/img/logos/symfony_com.png" alt="Symfony" />
    </div>
</div>

<hr>
<br>

## Write-ups, talks & disclosed reports

<style>
  .featured-writeup {
    display: flow-root;
    margin-bottom: 24px;
  }
  .featured-writeup img {
    float: right;
    width: 345px;
    max-width: 45%;
    height: auto;
    margin: 0 0 20px 32px;
    border: 1px solid rgba(124, 255, 0, 0.2);
  }
  @media (max-width: 640px) {
    .featured-writeup img {
      float: none;
      display: block;
      max-width: 100%;
      margin: 0 auto 20px;
    }
  }
</style>

{% for highlight in page.featured_writeups %}
  {% assign entries = site[highlight.collection] %}
  {% assign entry = entries | where: 'slug', highlight.slug | first %}
  {% if entry %}
    {% assign entry_date = entry.latest_event_date | default: entry.date %}
    {% assign entry_image = entry.image.path | default: entry.image %}
<article class="featured-writeup">
  <h3><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h3>
  <a href="{{ entry.url | relative_url }}">
    <img src="{{ entry_image | relative_url }}" alt="{{ entry.title | escape }}" loading="lazy">
  </a>
  {% if highlight.collection == 'talks' %}
  <h4>{{ entry.events.first.event | escape }}</h4>
  {% endif %}
  <small>
    <time datetime="{{ entry_date | date: '%Y-%m-%d' }}">{{ entry_date | date: '%B %-d, %Y' }}</time>
    {% if highlight.collection == 'talks' %}
    <span>({{ entry.events.first.location | escape }})</span>
    {% else %}
      {% assign minutes = entry.content | strip_html | number_of_words | divided_by: 180 | at_least: 1 %}
    <span> | {{ minutes }} minutes to read</span>
    {% endif %}
  </small>
  <p><em>{{ entry.excerpt | strip_html | strip | truncatewords: 100 | escape }}</em></p>
</article>
<hr>
<br>
  {% endif %}
{% endfor %}

<article>
  <h3>
    <a href="/blog/2021-11-25-wordpress-plugin-confusion-update-can-get-you-pwned/">
      WordPress Plugin Confusion: How an update can get you pwned
    </a>
  </h3>
  <a href="/blog/2021-11-25-wordpress-plugin-confusion-update-can-get-you-pwned/">
      <img src="/assets/img/posts/2021-11-25-wordpress-plugin-confusion-update-can-get-you-pwned.png" align="right" height="230" alt="WordPress Plugin Confusion: How an update can get you pwned" title="" style="border: 1px solid rgba(124, 255, 0, 0.2);
                  margin: 0px 0px 40px 40px">
  </a><em>
  <time datetime="2021-11-25">November 25, 2021</time>
  <span> | </span> 22 minutes to read</em>
  <br>
  <br>
  <em>tl;dr: Like the novel “Dependency Confusion” supply chain attack, it is possible to take over internally developed WordPress plugins unclaimed on the wordpress.org registry. Updating the plugin might result in the RCE or installing a PHP backdoor. You can use wp_update_confusion.py to scan for potential targets. To protect your website, please read this announcement.
</em>
</article>


<br>
<hr>
<br>

<article>
<a href="/talks/2021-11-25-wordpress-supply-chain/">
    <img src="/assets/img/talks/2021-11-25-wordpress-supply-chain.png" align="right" height="230" alt="WordPress Supply Chain Attack" title="" style="border: 1px solid rgba(124, 255, 0, 0.2);
                margin: 10px 0px 40px 40px">
</a>
<h3>
    <a href="/talks/2021-11-25-wordpress-supply-chain/">WordPress Supply Chain Attack</a>
</h3>

<h4>OWASP Czech Chapter Meeting</h4>
<small>
<time datetime="2021-11-25">
    November 25, 2021
</time>
<span>(Prague, Czechia)</span>
</small>
<br>

<p>
    <em>Novel attack vector affecting WordPress websites. This talk will focus on the research from the beginning, explaining the motivation and exploration phase. A new scanner tool will be released, along with the Docker container for local testing. Lastly, you will get a chance to see the redacted results from the bug bounty hunting, recon process, and struggle with triage of the reports. TBU, currently still a 0day :)
</em>
    </p>
</article>

<hr>
<br>
<article>
  
  <h3>
    <a href="/blog/2021-02-16-wp-gdpr-compliance-unauthenticated-xss/">
      WP GDPR Compliance &lt;= 1.5.5 - Unauthenticated XSS
    </a>
  </h3>
  <a href="/blog/2021-02-16-wp-gdpr-compliance-unauthenticated-xss/">
      <img src="/assets/img/posts/2021-02-16-wp-gdpr-compliance-unauthenticated-xss.png" align="right" height="230" alt="WP GDPR Compliance &lt;= 1.5.5 - Unauthenticated XSS" title="" style="border: 1px solid rgba(124, 255, 0, 0.2);
                  margin: 0px 0px 40px 40px">
  </a>
  <em><small>
  <time datetime="2021-02-16">February 16, 2021</time>
  <span> | </span>
  7 minutes to read
</small>
</em>

  <br>
  <br>
  <em>tl;dr: The GDPR Compliance &lt;= 1.5.5 plugin allowed unauthenticated users to exploit Stored Cross-Site Scripting (XSS) in the administration panel, which might lead to the privilege escalation. That was due to clients’ IP Addresses reflected in the plugin’s dashboard without being correctly validated or escaped.
</em><br><br><br><br>
</article>

<hr>
<br>


<article>
  <h3>
    <a href="/blog/2020-09-07-hacking-nodejs-url-api/">
      Hacking Node.js legacy URL API
    </a>
  </h3>
  <a href="/blog/2020-09-07-hacking-nodejs-url-api/">
      <img src="/assets/img/posts/2020-09-07-hacking-nodejs-url-api.png" align="right" height="230" alt="Hacking Node.js legacy URL API" title="" style="border: 1px solid rgba(124, 255, 0, 0.2);
                  margin: 0px 0px 40px 40px">
  </a>
  <em><small>
  <time datetime="2020-09-07">September 07, 2020</time>
  <span> | </span>
  8 minutes to read
</small></em>
  <br>
  <br>
  <em>Our security engineers ensure the highest possible safety of our services. Their weapon of choice? Penetration testing. It is a simulation of a cyber-attack conducted by authorized developers to discover and penetrate any security vulnerabilities in the system/app/service the team is developing. Other proactive steps include secure code review, dependency scanning, SAST, and asset monitoring.
</em>
</article>
<br>

<hr>
<br>

<article>
  

  <h3>
    <a href="/blog/2020-03-25-all-in-one-wp-migration/">
      All-in-One WP Migration &lt;=7.14 Arbitrary Backup Download
    </a>
  </h3>
  <a href="/blog/2020-03-25-all-in-one-wp-migration/">
      <img src="/assets/img/posts/2020-03-25-all-in-one-wp-migration.png" align="right" height="230" alt="All-in-One WP Migration &lt;=7.14 Arbitrary Backup Download" title="" style="border: 1px solid rgba(124, 255, 0, 0.2);
                  margin: 0px 0px 40px 40px">
  </a>
  <em><small>
  <time datetime="2020-03-25">March 25, 2020</time>
  <span> | </span>

  3 minutes to read
</small></em>

  <br>
  <br>
  <em>
    A long time ago, I made a stupid decision to use WordPress for this blog about offensive website security. Since then, I learned a lot. I will be releasing a plugin to defend against XML-RPC attacks and guide how to generate a static HTML site in upcoming weeks.
</em>
</article>
<br><br><br>

<hr>
<br>

## Responsible Disclosure Details

<style>
@media (max-width: 640px) {

  table,
  thead,
  tbody,
  th,
  td,
  tr {
    display: block;
    width: 100%;
  }

  thead {
    display: none;
  }

  tr {
    margin-bottom: 1.5em;
    border-bottom: 2px solid rgba(124, 255, 0, 0.2);
    padding-bottom: 1em;
  }

  td {
    border: none;
    padding: 0.4em 0;
  }

  td::before {
    display: block;
    font-weight: 600;
    color: #7cff00;
    margin-bottom: 0.2em;
  }

  td:nth-of-type(1)::before {
    content: "Website";
  }

  td:nth-of-type(2)::before {
    content: "Vulnerability Details";
  }

  td:nth-of-type(3)::before {
    content: "References";
  }
}

</style>
<table>
    <thead>
        <tr>
            <th>Website</th><th>Vulnerability Details</th><th>References</th>
        </tr>
    </thead>
    <tbody>
        {% assign reddit_post = site.posts | where: 'slug', 'android-reddit-cache' | first %}
        {% if reddit_post %}
        <tr>
            <td>Reddit</td>
            <td>Exported ShareActivity exposes private Apollo cache databases</td>
            <td><a href="{{ reddit_post.url | relative_url }}">[write-up]</a></td>
        </tr>
        {% endif %}
        <tr>
            <td>Symfony</td>
            <td>JSONPath denial of service / CVE-2026-135804</td>
            <td><a target="_blank" rel="noopener noreferrer"
                href="https://github.com/symfony/symfony/security/advisories/GHSA-cpww-5vpx-72x7">[advisory]</a></td>
        </tr>
        <tr>
            <td>WordPress.org</td>
            <td>WordPress Plugin Confusion / CVE-2021-44223</td>
            <td><a target="_blank"
                href="https://vavkamil.cz/blog/2021-11-25-wordpress-plugin-confusion-update-can-get-you-pwned/">
            [write-up]</a></td>
        </tr>
        <tr>
            <td>Node.js</td>
            <td>Hacking Node.js legacy URL API</td>
            <td><a target="_blank"
                href="https://vavkamil.cz/blog/2020-09-07-hacking-nodejs-url-api/">
            [write-up]</a></td>
        </tr>
        <tr>
            <td>Costa</td>
            <td>Hacking a Cruise Ship</td>
            <td><a target="_blank"
                href="https://vavkamil.cz/talks/2023-11-08-hacking-cruise-ship/">
            [write-up]</a></td>
        </tr>
        <tr>
            <td>Drmax.cz</td>
            <td>0click Account Takeover via API (password reset)</td>
            <td><a target="_blank"
                href="https://vavkamil.cz/talks/2025-09-30-hacking-pharmacy/">
            [write-up]</a></td>
        </tr>
        <tr>
            <td>Strong.tv</td>
            <td>Unauthenticated Remote DoS Exploit in SRT 43UB6203 smart TV</td>
            <td><a target="_blank"
                href="https://vavkamil.cz/blog/2021-03-11-exploiting-remote-dos-vulnerability-in-my-not-so-smart-tv/">
            [write-up]</a></td>
        </tr>
        <tr>
            <td>o2.cz</td>
            <td>Disclosure of invoices and PII via android app API (IDORs)</td>
            <td><a target="_blank"
                href="https://vavkamil.cz/blog/2019-09-15-how-to-bypass-android-certificate-pinning-and-intercept-ssl-traffic/">
            [write-up]</a></td>
        </tr>
        <tr>
            <td>mdBook (Rust)</td>
            <td>Reflected XSS in search function</td>
            <td><a target="_blank"
                href="https://blog.rust-lang.org/2021/01/04/mdbook-security-advisory.html">
            CVE-2020-26297</a></td>
        </tr>
        <tr>
            <td>Kubernetes</td>
            <td>Reflected XSS in docs page  kubernetes-csi.github.io</td>
            <td><a target="_blank"
                href="https://hackerone.com/reports/1073514">
            h1 report</a></td>
        </tr>
        <tr>
            <td>WordPress.com</td>
            <td>Insufficient DKIM record with RSA 512-bit key used</td>
            <td><a target="_blank"
                href="https://hackerone.com/reports/550937">
            h1 report</a></td>
        </tr>
        <tr>
            <td>Trezor.io</td>
            <td>Misconfigured CORS - CORS bypass via null origin</td>
            <td><a target="_blank"
                href="https://github.com/trezor/trezord-go/commit/ddead55bc0d8c332ce8d4beb2491dd49cbdec49d">
            GitHub issue</a></td>
        </tr>
        <tr>
            <td>Pirati</td>
            <td>Reflected XSS Found via source code review</td>
            <td><a target="_blank"
                href="https://github.com/pirati-web/socialnisystem.cz/issues/1">
            GitHub issue</a></td>
        </tr>
        <tr>
            <td>Whalebone.io</td>
            <td>Swagger UI XSS</td>
            <td></td>
        </tr>
        <tr>
            <td>Marshall</td>
            <td>Orders API IDOR - PII Disclosure</td>
            <td><a target="_blank"
                href="https://www.marshall.com/us/en/policies/security">
            Security</a></td>
        </tr>
        <tr>
            <td>cz.nic</td>
            <td>IDOR hidden whois data for CZ tld</td>
            <td><a target="_blank"
                href="https://www.nic.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Seznam.cz</td>
            <td>XSS, Cookie bomb (DoS)</td>
            <td><a target="_blank"
                href="https://seznam.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Rohlik.cz</td>
            <td>Multiple XSS, web cache deception, open redirects</td>
            <td><a target="_blank"
                href="https://www.rohlik.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Airbank.cz</td>
            <td>Disclosed Twitter API keys (full access & ability to tweet)</td>
            <td><a target="_blank"
                href="https://www.airbank.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Zive.cz</td>
            <td>Multiple XSS and broken logic in SSO (Account takeover)</td>
            <td><a target="_blank"
                href="https://www.zive.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Trezor.io</td>
            <td>Wiki Open redirect & docs XSS</td>
            <td><a target="_blank"
                href="https://trezor.io/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Protonmail</td>
            <td>Reflected XSS via .svg file (Drive)</td>
            <td><a target="_blank"
                href="https://proton.me/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Protonmail</td>
            <td>RLO spoofing - Spoofing file extension via share link (Drive)</td>
            <td><a target="_blank"
                href="https://proton.me/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Notino.cz</td>
            <td>Reflected XSS in seach</td>
            <td><a target="_blank"
                href="https://www.notino.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Airbank.cz</td>
            <td>Reflected Dom XSS via POST request</td>
            <td><a target="_blank"
                href="https://www.airbank.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Airbank.cz</td>
            <td>Unrestricted file upload API allows to upload any file</td>
            <td><a target="_blank"
                href="https://www.airbank.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Active24.cz</td>
            <td>Dom based XSS in domain search</td>
            <td><a target="_blank"
                href="https://www.active24.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Gopay.com</td>
            <td>Stored XSS in WordPress (CVE-2019-11869)</td>
            <td><a target="_blank"
                href="https://www.gopay.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Trezor.io</td>
            <td>Disclosure of user IPs via debug MessageEvent (Domain takeover)</td>
            <td><a target="_blank"
                href="https://trezor.io/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Rohlik.cz</td>
            <td>Access to Google calendar revealing sensitive info</td>
            <td><a target="_blank"
                href="https://www.rohlik.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>CSFD.cz</td>
            <td>Multiple XSS, IDOR vulnerabilities (Account takeover)</td>
            <td><a target="_blank"
                href="https://www.csfd.cz/vyvojari/">
            Hall of Fame</a></td>
        </tr>
        <tr>
            <td>t-mobile.cz</td>
            <td>Multiple CSRF, XSS vulnerabilities</td>
            <td><a target="_blank"
                href="https://www.t-mobile.cz/bug-bounty/zed-slavy">
            Hall of Fame</a></td>
        </tr>
        <tr>
            <td>Zive.cz</td>
            <td>Multiple XSS vulnerabilities</td>
            <td><a target="_blank"
                href="https://www.zive.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Mall.cz</td>
            <td>XSS in Angular Template</td>
            <td><a target="_blank"
                href="https://allegro.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Alza.cz</td>
            <td>XSS filter bypass, orders IDOR (PII)</td>
            <td><a target="_blank"
                href="https://www.alza.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Heureka.cz</td>
            <td>Multiple XSS vulnerabilities</td>
            <td><a target="_blank"
                href="https://heureka.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Seznam.cz</td>
            <td>Account takeover / Multiple XSS -> CSP bypass -> CSRF</td>
            <td><a target="_blank"
                href="https://seznam.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Kiwi.com</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://www.kiwi.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Deepnote.com</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://deepnote.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Liferay.com</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://www.liferay.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Sportega.cz</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://www.sportega.cz/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Apify.com</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://apify.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Printify.com</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://printify.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Printful.com</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://printful.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>TunaSec.com</td>
            <td>Multiple vulnerabilities</td>
            <td><a target="_blank"
                href="https://tunasec.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Engeto.cz</td>
            <td>Multiple vulnerabilities</td>
            <td></td>
        </tr>
        <tr>
            <td>Subreg.cz</td>
            <td>Multiple Reflected & Dom based XSS</td>
            <td></td>
        </tr>
        <tr>
            <td>Prospanek.cz</td>
            <td>Reflected XSS in search</td>
            <td></td>
        </tr>
        <tr>
            <td>Damejidlo.cz</td>
            <td>Reflected XSS in restaurants archive</td>
            <td></td>
        </tr>
        <tr>
            <td>idos.cz</td>
            <td>Multiple XSS, Arbitrary File Download, Source-code disclosure</td>
            <td></td>
        </tr>
        <tr>
            <td>UPC.cz</td>
            <td>Reflected XSS / Unvalidated redirect</td>
            <td></td>
        </tr>
        <tr>
            <td>cd.cz</td>
            <td>Misconfigured API (PII leak in JavaScript, CORS)</td>
            <td></td>
        </tr>
        <tr>
            <td>Fler.cz</td>
            <td>CORS misconfiguration - Disclosure of PII via JavaScript exploit</td>
            <td></td>
        </tr>
        <tr>
            <td>Drmax.cz</td>
            <td>CORS misconfiguration - Disclosure of PII via JavaScript exploit</td>
            <td></td>
        </tr>
        <tr>
            <td>Tele3.cz</td>
            <td>SQLi - Blind based SQL Injection</td>
            <td></td>
        </tr>
        <tr>
            <td>Tsbohemia.cz</td>
            <td>Dom based XSS in search function</td>
            <td></td>
        </tr>
        <tr>
            <td>Philips-hue</td>
            <td>CORS misconfiguration</td>
            <td></td>
        </tr>
        <tr>
            <td>Nivea</td>
            <td>SQLi</td>
            <td></td>
        </tr>
        <tr>
            <td>Cloudflare.com</td>
            <td>??</td>
            <td><a target="_blank"
                href="https://www.cloudflare.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Spotify</td>
            <td>??</td>
            <td><a target="_blank"
                href="https://www.spotify.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Atlassian</td>
            <td>??</td>
            <td><a target="_blank"
                href="https://www.atlassian.com/.well-known/security.txt">
            security.txt</a></td>
        </tr>
        <tr>
            <td>Evernote</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Starbucks</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Fitbit</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>LastPass</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Tesla</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Ford</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Logitech</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Sony</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Wordpress</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Smartsheet</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Quora</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Bugcrowd</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>SendSafely</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Recorded Future</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Mars</td>
            <td>??</td>
            <td></td>
        </tr>
        <tr>
            <td>Pinterest</td>
            <td>??</td>
            <td></td>
        </tr>
    </tbody>
</table>
