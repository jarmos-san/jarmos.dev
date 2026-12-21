<script setup lang="ts">
  import { useSeoMeta } from "#imports";

  useSeoMeta({
    description:
      "Learn how affiliate links, commissions, product recommendations, and third-party partnerships work on jarmos.dev.",
    ogDescription:
      "Information about affiliate relationships, commissions, and editorial independence on jarmos.dev.",
    ogTitle: "Affiliate Disclosure | jarmos.dev",
    robots: "index, follow",
    title: "Affiliate Disclosure",
  });

  const lastUpdated = "21 December 2026";
</script>

<template>
  <article class="mt-8 mb-12 px-5 md:px-16 lg:px-28 xl:px-56">
    <!-- Page header -->
    <header
      class="mb-6 rounded-2xl border border-white/10 bg-white/5 p-8 backdrop-blur-md md:p-12 lg:p-14"
    >
      <div
        class="mb-4 inline-flex items-center gap-2 text-xs font-medium tracking-wider text-[#7ab6d9]"
      >
        <Icon name="material-symbols:info-outline" class="size-4" />
        WEBSITE POLICY
      </div>

      <h1
        class="mb-4 bg-linear-to-r from-[#b0fbbc] to-[#82f9a1] bg-clip-text text-3xl leading-tight font-bold text-transparent [text-shadow:0_0_1rem_rgba(131,249,162,0.3)] md:text-4xl lg:text-5xl"
      >
        Affiliate Disclosure
      </h1>

      <p
        class="max-w-3xl text-base leading-relaxed text-[#ecf8ff]/80 md:text-lg"
      >
        Transparency and editorial independence matter. This page explains how
        affiliate links work on jarmos.dev, how they support this website, and
        what you should know when interacting with them.
      </p>

      <div class="mt-6 flex items-center gap-2 text-xs text-[#7ab6d9]/70">
        <Icon name="material-symbols:calendar-month" class="size-4" />
        Last updated: {{ lastUpdated }}
      </div>
    </header>

    <!-- Disclosure content -->
    <section
      class="rounded-2xl border border-white/10 bg-white/5 p-8 backdrop-blur-md md:p-12 lg:p-14"
    >
      <div class="max-w-none text-[#ecf8ff] [&_p]:py-2">
        <p>
          Some links published on jarmos.dev are affiliate links. This means I
          may earn a commission when you purchase a product, subscribe to a
          service, or complete another qualifying action through those links.
          These commissions help support the maintenance and continued
          publication of free technical content on this website.
        </p>

        <p>
          By using this website, you acknowledge the practices described in this
          disclosure.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          1. What Is Affiliate Marketing?
        </h2>

        <p>
          Affiliate marketing is a form of performance-based marketing in which
          a website owner earns a commission by referring visitors to
          third-party products or services.
        </p>

        <p>
          Some links on jarmos.dev contain unique referral identifiers that
          allow merchants or affiliate networks to attribute qualifying
          purchases or other actions to this website.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          2. Affiliate Relationships and Commissions
        </h2>

        <p>
          jarmos.dev may participate in affiliate programmes operated by
          third-party companies, affiliate networks, and service providers.
          These may include:
        </p>

        <ul class="my-4 list-disc space-y-2 pl-6 text-[#ecf8ff]/90">
          <li class="leading-relaxed">
            E-commerce marketplaces and online retailers.
          </li>
          <li class="leading-relaxed">Web hosting and VPS providers.</li>
          <li class="leading-relaxed">
            Cloud infrastructure and technology providers.
          </li>
          <li class="leading-relaxed">
            Software-as-a-Service (SaaS) platforms.
          </li>
          <li class="leading-relaxed">
            Developer tools and productivity software.
          </li>
          <li class="leading-relaxed">
            Other products and services relevant to technology.
          </li>
        </ul>

        <p>
          Compensation may take the form of a percentage of a qualifying
          purchase, a fixed referral fee, a recurring commission, or another
          agreed arrangement. The applicable commission structure depends on the
          respective affiliate programme.
        </p>

        <p>
          Not every link on this website is an affiliate link. Only links
          associated with an applicable commercial relationship should be
          treated as such.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          3. How Affiliate Links Affect Your Purchase
        </h2>

        <p>
          Using an affiliate link generally does not increase the price you pay
          for a product or service. Commissions are typically paid by the
          merchant, service provider, or affiliate network.
        </p>

        <p>
          However, final prices, discounts, subscription fees, taxes, and other
          charges are determined by the respective provider and are subject to
          change.
        </p>

        <p>
          You are not obligated to purchase anything through an affiliate link.
          You may visit the provider's website directly if you prefer.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          4. Editorial Independence and Product Recommendations
        </h2>

        <p>
          Maintaining editorial independence is a priority. Affiliate
          relationships do not guarantee positive coverage, favourable reviews,
          or recommendations on jarmos.dev.
        </p>

        <p>
          Product and service recommendations are intended to be based on their
          relevance, technical suitability, available information, and, where
          applicable, personal experience.
        </p>

        <ul class="my-4 list-disc space-y-2 pl-6 text-[#ecf8ff]/90">
          <li class="leading-relaxed">
            Affiliate compensation does not determine technical conclusions or
            opinions.
          </li>
          <li class="leading-relaxed">
            I aim to distinguish personal experience from information obtained
            through documentation, research, or third-party sources.
          </li>
          <li class="leading-relaxed">
            I do not claim to have personally tested a product or service unless
            I have actually done so.
          </li>
          <li class="leading-relaxed">
            I reserve the right to discuss the advantages, disadvantages,
            limitations, and alternatives of any product or service.
          </li>
          <li class="leading-relaxed">
            Recommendations may be updated or removed when products, services,
            or their terms change.
          </li>
        </ul>

        <p>
          The presence of an affiliate link should not be interpreted as a
          guarantee that a product or service is suitable for your particular
          requirements.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          5. Disclosure of Commercial Relationships
        </h2>

        <p>
          In accordance with applicable advertising and consumer protection
          requirements, material commercial relationships are disclosed to
          readers.
        </p>

        <p>
          Affiliate links and sponsored recommendations may be identified using
          labels such as Affiliate, Advertisement, Sponsored, or Partnership.
        </p>

        <p>
          Disclosures may appear alongside individual links, within
          recommendation components, or near relevant promotional content. They
          are intended to be clear, prominent, understandable, and reasonably
          accessible before readers interact with promotional links.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          6. Third-Party Products and Services
        </h2>

        <p>
          Affiliate links redirect visitors to websites and services operated by
          independent third parties. jarmos.dev does not own, operate, control,
          or manage those external websites unless explicitly stated otherwise.
        </p>

        <p>Consequently:</p>

        <ul class="my-4 list-disc space-y-2 pl-6 text-[#ecf8ff]/90">
          <li class="leading-relaxed">
            Product descriptions, specifications, features, and availability are
            determined by the respective providers.
          </li>
          <li class="leading-relaxed">
            Pricing, subscription terms, discounts, and promotional offers may
            change without notice.
          </li>
          <li class="leading-relaxed">
            Purchases and subscriptions are subject to the provider's applicable
            terms and conditions.
          </li>
          <li class="leading-relaxed">
            Refunds, cancellations, warranties, billing disputes, and customer
            support are handled by the respective provider.
          </li>
          <li class="leading-relaxed">
            Personal and payment information submitted to third-party websites
            is governed by their respective privacy policies and applicable
            terms.
          </li>
        </ul>

        <p>
          Please review the relevant provider's documentation, policies, and
          contractual terms before making a purchase or subscribing to a
          service.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          7. Accuracy of Information and Advertising Claims
        </h2>

        <p>
          I make reasonable efforts to ensure that information published on
          jarmos.dev is accurate and relevant at the time of publication.
          However, third-party products and services may change over time.
          Features, pricing, availability, technical specifications, and
          promotional conditions may become outdated.
        </p>

        <p>
          I do not intentionally publish misleading product descriptions,
          fabricated endorsements, or unsubstantiated performance claims.
          Product recommendations and endorsements should reflect genuine
          opinions and be supported by adequate information or experience.
        </p>

        <p>
          Readers should independently verify important product information with
          the respective provider before making purchasing decisions.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          8. Affiliate Tracking and Cookies
        </h2>

        <p>
          Affiliate programmes may use cookies, referral identifiers, tracking
          parameters, or other attribution mechanisms to associate a visitor's
          activity with a referral source.
        </p>

        <p>Information collected for attribution may include:</p>

        <ul class="my-4 list-disc space-y-2 pl-6 text-[#ecf8ff]/90">
          <li class="leading-relaxed">The referral source.</li>
          <li class="leading-relaxed">
            The affiliate identifier associated with the link.
          </li>
          <li class="leading-relaxed">The date and time of the referral.</li>
          <li class="leading-relaxed">
            Whether a qualifying action or purchase occurred.
          </li>
          <li class="leading-relaxed">
            Other information required for attribution, fraud prevention, and
            commission calculation.
          </li>
        </ul>

        <p>
          The collection and processing of such information are governed by the
          respective third party's privacy policy and applicable laws.
          jarmos.dev does not control tracking technologies or data processing
          practices implemented by independent affiliate providers.
        </p>

        <p>
          For additional information about data collection and privacy practices
          on this website, please refer to the
          <NuxtLink to="/privacy-policy">Privacy Policy</NuxtLink>.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          9. Applicable Laws and Advertising Standards in India
        </h2>

        <p>
          Affiliate marketing activities on jarmos.dev are intended to follow
          applicable Indian laws, regulations, and relevant advertising
          standards.
        </p>

        <h3 class="mt-6 mb-3 text-lg leading-snug font-semibold text-[#82f9a1]">
          9.1 Consumer Protection Act, 2019
        </h3>

        <p>
          The Consumer Protection Act, 2019 establishes a framework for
          protecting consumer interests and addressing unfair trade practices
          and misleading advertisements.
        </p>

        <p>
          Its applicable provisions are relevant to commercial communications,
          representations, and endorsements that may influence consumer
          purchasing decisions.
        </p>

        <p>
          Official reference:
          <a
            href="https://www.indiacode.nic.in/indiacode/handle/123456789/15256"
            target="_blank"
            rel="noopener noreferrer"
          >
            Consumer Protection Act, 2019 - India Code </a
          >.
        </p>

        <h3 class="mt-6 mb-3 text-lg leading-snug font-semibold text-[#82f9a1]">
          9.2 CCPA Guidelines for Prevention of Misleading Advertisements and
          Endorsements for Misleading Advertisements, 2022
        </h3>

        <p>
          The Central Consumer Protection Authority (CCPA) issued these
          guidelines under the Consumer Protection Act, 2019.
        </p>

        <p>
          The guidelines address truthful advertising, misleading claims,
          disclaimers, endorsements, and the responsibilities of relevant
          parties involved in advertising.
        </p>

        <p>
          Commercial representations and endorsements published on this website
          should be consistent with applicable requirements.
        </p>

        <p>
          Official reference:
          <a
            href="https://consumeraffairs.nic.in/sites/default/files/CCPA_Notification.pdf"
            target="_blank"
            rel="noopener noreferrer"
          >
            CCPA Advertising and Endorsement Guidelines, 2022 </a
          >.
        </p>

        <h3 class="mt-6 mb-3 text-lg leading-snug font-semibold text-[#82f9a1]">
          9.3 Advertising Standards Council of India (ASCI) Guidelines
        </h3>

        <p>
          The Advertising Standards Council of India (ASCI) provides
          self-regulatory advertising standards, including guidelines concerning
          advertising and influencer disclosures in digital media.
        </p>

        <p>
          These standards emphasise transparent commercial disclosures, truthful
          representations, and distinguishing promotional content from
          independent editorial content.
        </p>

        <p>
          I aim to follow applicable ASCI standards and recommendations when
          publishing affiliate-related promotional content.
        </p>

        <p>
          Official reference:
          <a
            href="https://www.ascionline.in/"
            target="_blank"
            rel="noopener noreferrer"
          >
            Advertising Standards Council of India </a
          >.
        </p>

        <h3 class="mt-6 mb-3 text-lg leading-snug font-semibold text-[#82f9a1]">
          9.4 Data Protection and Privacy Requirements
        </h3>

        <p>
          Where applicable, personal data processing associated with this
          website and its affiliate-related activities is intended to comply
          with relevant Indian data protection requirements, including the
          Digital Personal Data Protection Act, 2023 and applicable rules and
          commencement notifications.
        </p>

        <p>
          For further details, please consult the website's Privacy Policy.
          Nothing in this disclosure is intended to exclude or override
          statutory rights or obligations under applicable law.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          10. Limitation of Responsibility
        </h2>

        <p>
          Affiliate recommendations and links are provided for informational and
          convenience purposes.
        </p>

        <p>To the extent permitted by applicable law:</p>

        <ul class="my-4 list-disc space-y-2 pl-6 text-[#ecf8ff]/90">
          <li class="leading-relaxed">
            jarmos.dev does not guarantee the availability, performance,
            reliability, or suitability of third-party products or services.
          </li>
          <li class="leading-relaxed">
            jarmos.dev is not responsible for changes to third-party pricing,
            features, subscriptions, or promotional offers.
          </li>
          <li class="leading-relaxed">
            jarmos.dev does not control the fulfilment of orders, provision of
            services, or resolution of disputes by third-party providers.
          </li>
          <li class="leading-relaxed">
            Readers are responsible for evaluating whether a product or service
            meets their individual requirements before purchasing it.
          </li>
        </ul>

        <p>
          Nothing in this section limits liability or removes consumer
          protections where such limitations are prohibited by applicable law.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          11. Changes to This Disclosure
        </h2>

        <p>
          This Affiliate Disclosure may be updated periodically to reflect
          changes in affiliate partnerships, website practices, applicable laws,
          regulations, or advertising standards.
        </p>

        <p>
          Any revised version will be published on this page with an updated
          revision date. Readers are encouraged to review this page
          periodically.
        </p>

        <h2 class="mt-8 mb-4 text-xl leading-snug font-semibold text-[#b0fbbc]">
          12. Contact
        </h2>

        <p>
          If you have questions, concerns, or requests regarding this Affiliate
          Disclosure or any commercial relationship associated with jarmos.dev,
          please get in touch through the
          <NuxtLink to="/contact">Contact page</NuxtLink>.
        </p>

        <Separator
          class="my-8 h-px bg-linear-to-r from-transparent via-white/20 to-transparent"
        />

        <p class="text-sm text-white/60">
          Thank you for supporting jarmos.dev and its independent technical
          content. Your trust matters, and I aim to maintain transparency in
          every commercial relationship associated with this website.
        </p>
      </div>
    </section>
  </article>
</template>
