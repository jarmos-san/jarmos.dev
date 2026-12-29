<script setup lang="ts">
  import { Separator } from "reka-ui";

  import { useRoute } from "#imports";

  /** @description Represents an external social media profile or contact link. */
  interface SocialHandle {
    /**
     * @description Iconify icon identifier used to render the social media
     * icon.
     */
    icon: string;

    /** @description URL of the social media profile or contact destination. */
    href: string;

    /** @description Accessible label describing the link's destination. */
    label?: string;
  }

  /** @description Represents an internal navigation link in the footer. */
  interface NavLink {
    /** @description Text displayed for the navigation link. */
    label: string;

    /** @description Internal route associated with the navigation link. */
    href: string;
  }

  // A tagline on the footer.
  const footerTagline =
    "Software engineering, technology and everything in between.";

  // The footer links rendered on the footer component.
  // The order matters and decides how they're rendered in the footer component.
  const navLinks: NavLink[] = [
    { href: "/", label: "Home" },
    { href: "/about-me", label: "About Me" },
    { href: "/blogs", label: "Blogs" },
    { href: "/drafts", label: "Drafts" },
    { href: "/projects", label: "Projects" },
    { href: "/legal", label: "Legal" },
  ];

  // Get the parameters and other details of the current route.
  const route = useRoute();

  // An array of all the social media handles I use.
  // The order matters in how the handles are rendered.
  const socialHandles: SocialHandle[] = [
    { href: "mailto:contact@jarmos.dev", icon: "mdi:gmail" },
    { href: "https://github.com/jarmos-san", icon: "mdi:github" },
    { href: "https://www.linkedin.com/in/jarmos", icon: "mdi:linkedin" },
    { href: "https://www.instagram.com/jarmos.san", icon: "mdi:instagram" },
    { href: "https://x.com/jarmosan", icon: "mdi:twitter" },
    { href: "https://jarmos.dev/rss.xml", icon: "mdi:rss" },
  ];

  // The copyright message
  const copyrightMsg = `&copy; 2018-${new Date().getFullYear()} Somraj Saha`;
  const copyrightTagline = "Built in the open, shared with everyone. ❤️";
</script>

<template>
  <footer
    :class="[
      'grid grid-cols-1 gap-8 px-8 pb-6 text-white md:grid-cols-3',
      'md:justify-items-center md:px-16 lg:px-28 xl:px-56',
    ]"
  >
    <!-- Brand information -->
    <div class="flex flex-col gap-2 md:justify-self-start">
      <NuxtLink to="/" class="w-fit font-mono text-2xl font-bold">
        <span class="transition-colors duration-200 hover:text-green-200"
          >jarmos</span
        >
        <span class="text-[#ecf8ff]/50">.dev</span>
      </NuxtLink>

      <p class="max-w-3xs text-sm text-white/50">
        {{ footerTagline }}
      </p>
    </div>

    <!-- Navigation links -->
    <nav class="flex flex-col gap-3">
      <h2 class="font-bold">Explore</h2>

      <ol
        :class="[
          'grid grid-cols-2 gap-4 text-sm text-white/75 md:grid-cols-3 md:gap-6 lg:flex',
          'lg:gap-4',
        ]"
      >
        <li
          v-for="link in navLinks"
          :key="link.href"
          :aria-current="route.path === link.href ? 'page' : undefined"
          :class="[
            'transition-colors duration-200 hover:text-green-200',
            route.path === link.href ? 'text-green-200' : undefined,
          ]"
        >
          <NuxtLink :to="link.href">
            {{ link.label }}
          </NuxtLink>
        </li>
      </ol>
    </nav>

    <!-- Social media links -->
    <div class="flex flex-col gap-3 md:justify-self-end">
      <h2 class="font-bold">Connect</h2>

      <span class="inline-flex items-center gap-4">
        <a
          v-for="handle in socialHandles"
          :key="handle.href"
          :href="handle.href"
          target="_blank"
          rel="noopener noreferrer"
          :aria-label="handle.label"
        >
          <Icon
            :name="handle.icon"
            size="1.15rem"
            :class="[
              'text-white/80 transition-colors duration-200 hover:text-green-200',
              'focus-visible:outline-2 focus-visible:outline-offset-4',
            ]"
          />
        </a>
      </span>
    </div>

    <!-- Footer separator -->
    <Separator decorative class="col-span-full h-px w-full bg-white/10" />

    <!-- Copyright information -->
    <div
      :class="[
        'col-span-full flex w-full flex-col items-center gap-3 text-sm text-white/50',
        'md:flex-row md:justify-between',
      ]"
    >
      <small>
        <span v-html="copyrightMsg" />
      </small>

      <small>{{ copyrightTagline }}</small>
    </div>
  </footer>
</template>
