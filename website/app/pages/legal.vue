<script lang="ts" setup>
  import { useRoute } from "#imports";

  // Defines the structure of each legal document.
  interface Anchor {
    href: string;
    label: string;
    content?: string;
  }

  // Stores the current page path.
  const route = useRoute().path;

  // Defines the title and URL identifier of the legal page.
  const pageTitle: Anchor = {
    href: "legal",
    label: "Legal",
  };

  // Provides a brief description of the legal page.
  const pageDescription =
    "Legal information regarding the use of this website.";

  // Privacy policy covering analytics, comments, browser storage, and the handling of visitor PII.
  const privacyPolicy = `
<p>
  Your privacy matters to me. This website, <a href="/">jarmos.dev</a>, collects
  limited information to understand website usage, provide its features, and
  improve the overall reading experience. I use
  <strong><a href="https://umami.is" target="_blank">Umami Analytics</a></strong>,
  a privacy-focused web analytics platform, to collect aggregated usage
  statistics such as page views, referral sources, browser and operating
  system types, device categories, screen dimensions, and approximate
  geographical locations. Umami operates without tracking cookies. It may
  process your IP address to generate anonymous session identifiers and
  approximate location data, but your IP address is not stored as a standard
  analytics record. I do not use this information to identify individual
  visitors or build personal advertising profiles.
</p>

<p>
  This website uses
  <strong><a href="https://giscus.app" target="_blank">Giscus</a></strong>,
  a third-party commenting system powered by
  <a href="https://github.com/jarmos-san/jarmos.dev/discussions"
    target="_blank">GitHub Discussions</a>,
  to facilitate discussions and feedback on published content. If you choose
  to participate, your comments and reactions are stored through GitHub
  Discussions and are subject to
  <a href="https://github.com" target="_blank">GitHub</a>'s privacy policy
  and terms of service. Posting comments or reactions may require you to
  authenticate with GitHub and authorize the Giscus application. Additionally,
  this website uses browser storage to remember your display preferences,
  such as your preferred light or dark theme, so that these preferences
  persist between visits. These preferences are stored locally in your
  browser and are not used for analytics or advertising. You can remove
  this stored information by clearing your browser's site data, although
  doing so may reset your saved preferences.
</p>

<p>
  I do not sell, rent, or trade visitors' personal information. Information
  voluntarily provided through direct communication or third-party services
  is handled only for its intended purpose, subject to applicable legal
  obligations. External websites and services integrated into this website
  maintain their own privacy policies, and I encourage you to review those
  policies before interacting with them. This policy may be updated
  periodically to reflect changes in the website's functionality or
  applicable laws. If you have any questions, concerns, or privacy-related
  grievances regarding this website or its data practices, please reach out
  to me through the <a href="/contact-me">Contact Me</a> page. This website
  operates under the applicable laws and regulations of India.
</p>
`;

  // Distribution terms defining the licensing of website source code original written content.
  const distributionRights = `
<p>
  The source code of this website, including its design, implementation,
  and supporting infrastructure configurations, is publicly available for
  inspection, reuse, and modification. Unless otherwise specified, the
  website's source code is distributed under the <strong>MIT License</strong>.
  You are free to use, copy, modify, merge, publish, distribute, sublicense,
  and commercially exploit the source code, provided that you retain the
  original copyright and license notices in all copies or substantial
  portions of the software. For the complete terms and conditions, please
  refer to the
  <a
    href="https://github.com/Jarmos-san/jarmos.dev/blob/main/LICENSE"
    target="_blank"
    rel="noopener noreferrer"
  >LICENSE</a>
  file in the public GitHub repository.
</p>

<p>
  The written content published on this website, including blog articles,
  tutorials, technical documentation, and other original literary works,
  is licensed under the
  <strong>Creative Commons Attribution 4.0 International (CC BY 4.0)</strong>
  license, unless explicitly stated otherwise. You are free to share, copy,
  redistribute, adapt, and build upon this material for personal, educational,
  or commercial purposes, provided that you give appropriate credit, include
  a reference to the original source, provide a link to the applicable license,
  and indicate whether modifications were made. You must not imply endorsement
  by the original author or misrepresent the source of the material. You can
  review the complete licensing terms on the
  <a
    href="https://creativecommons.org/licenses/by/4.0/"
    target="_blank"
    rel="noopener noreferrer"
  >Creative Commons Attribution 4.0 International</a>
  website.
</p>

<p>
  These licensing arrangements apply only to materials that I own or have
  the authority to distribute under the stated licenses. Third-party
  materials, including trademarks, logos, images, illustrations, external
  resources, and referenced works, may be subject to separate copyright
  and licensing restrictions. Their inclusion on this website does not
  grant you additional rights to use or redistribute them. If you intend
  to reuse any material and are uncertain about its ownership or applicable
  licensing terms, please verify its original source and license before
  doing so. For questions concerning licensing, attribution, permissions,
  or distribution rights, you can reach out to me through the
  <a href="/contact-me">Contact Me</a> page.
</p>
`;

  // Terms governing website usage, content accuracy, liability, external links, and jurisdiction.
  const termsAndConditions = `
<p>
  By accessing or using <a href="https://jarmos.dev">jarmos.dev</a>,
  you agree to these terms and conditions. This website is a personal blog
  featuring technical articles, tutorials, opinions, and other informational
  content. All published material is intended for general informational and
  educational purposes and should not be considered professional advice.
</p>

<p>
  You may reuse, modify, and distribute the content and source code published
  on this website in accordance with their respective licences, as explained
  in the <a href="/distribution-rights">Distribution Rights</a> policy.
  You must not use this website for unlawful activities, infringe upon
  the rights of others, or attempt to disrupt its availability or security.
</p>

<p>
  I make reasonable efforts to keep published information accurate and up
  to date but do not guarantee its completeness, accuracy, or reliability.
  This website is provided on an "as is" and "as available" basis. To the
  extent permitted by applicable law, I shall not be liable for any loss
  or damage arising from your use of or reliance on this website or its
  content. External links are provided for convenience, and I am not
  responsible for the content or practices of third-party websites.
</p>

<p>
  I reserve the right to modify these terms at any time, with changes
  taking effect upon publication. Continued use of this website constitutes
  acceptance of the revised terms. These terms are governed by the applicable
  laws of India, and any disputes shall be subject to the jurisdiction of
  competent courts in India. For questions, concerns, or grievances, please
  reach out through the <a href="/contact-me">Contact Me</a> page.
</p>
`;

  // The legal documentation required by affiliate partners to use their links.
  const affiliateMarketing = `
<p>
  This blog may contain affiliate links to products and services. If you purchase
  something through these links, I may earn a commission at no additional cost to
  you. These commissions help support the maintenance and development of this
  website.
</p>

<p>
  Affiliate links do not influence my opinions, recommendations, or editorial
  content. I aim to provide honest, independent, and objective information based
  on my own research, experience, and assessment. I only recommend products and
  services that I believe may be useful to readers.
</p>

<p>
  Some links on this website may be affiliate links, and I make reasonable efforts
  to identify them clearly. However, you should independently evaluate any
  product or service before making a purchase. Any transaction, including
  pricing, refunds, warranties, and customer support, is subject to the respective
  third-party provider's terms and conditions.
</p>

<p>
  This disclosure is provided in accordance with applicable advertising and
  consumer protection requirements, including relevant guidelines issued by the
  Advertising Standards Council of India (ASCI). If you have questions about this
  disclosure, please contact me through the
  <a href="/contact-me">contact page</a>.
</p>
`;

  // Registers the legal documents displayed on the page.
  // Each entry maps a navigation anchor to its corresponding content.
  const docs: Anchor[] = [
    {
      content: privacyPolicy,
      href: "privacy-policy",
      label: "Privacy Policy",
    },
    {
      content: distributionRights,
      href: "distribution-rights",
      label: "Distribution Rights",
    },
    {
      content: termsAndConditions,
      href: "terms-and-conditions",
      label: "Terms & Conditions",
    },
    {
      content: affiliateMarketing,
      href: "affiliate-marketing",
      label: "Affiliate Marketing",
    },
  ];
</script>

<template>
  <article
    class="mt-8 mb-12 flex flex-col gap-6 px-5 text-[#ecf8ff] md:px-16 lg:px-28 xl:px-56"
  >
    <!-- The page header section -->
    <header
      :class="[
        'mb-6 rounded-2xl border border-white/10 bg-white/5 p-8 backdrop-blur-md md:p-12',
        'flex flex-col gap-6 lg:p-14',
      ]"
    >
      <!-- Header -->
      <h1
        :class="[
          'bg-linear-to-r from-[#b0fbbc] to-[#82f9a1] bg-clip-text text-3xl',
          'leading-tight font-bold text-transparent [text-shadow:0_0_1rem_rgba(131,249,162,0.3)]',
          'md:text-4xl lg:text-5xl',
        ]"
      >
        <NuxtLink :to="route">{{ pageTitle.label }}</NuxtLink>
      </h1>

      <!-- Page description -->
      <p>
        {{ pageDescription }}
      </p>

      <!-- Page anchor links -->
      <div class="flex gap-3">
        <div
          v-for="doc in docs"
          :key="doc.href"
          class="rounded-md border border-white/10 p-2"
        >
          <NuxtLink :to="`#${doc.href}`">{{ doc.label }}</NuxtLink>
        </div>
      </div>
    </header>

    <section v-for="doc in docs" :key="doc.href">
      <h2
        :id="doc.href"
        :class="[
          'my-4 bg-linear-to-r from-[#b0fbbc] to-[#82f9a1] bg-clip-text text-2xl leading-tight',
          'font-bold text-transparent [text-shadow:0_0_1rem_rgba(131,249,162,0.3)]',
        ]"
      >
        {{ doc.label }}
      </h2>

      <p v-html="doc.content" class="document-content" />
    </section>
  </article>
</template>

<style scoped>
  .document-content :deep(p) {
    margin: 1rem 0;
    line-height: 1.75;
  }

  .document-content :deep(a) {
    color: #7ab6d9;
    text-decoration: underline;
    text-underline-offset: 3px;
  }

  .document-content :deep(strong) {
    font-weight: 600;
  }
</style>
