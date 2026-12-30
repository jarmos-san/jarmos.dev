<script lang="ts" setup>
  import { Separator } from "reka-ui";

  import { useRoute } from "#imports";

  interface Props {
    href: string;
    title: string;
    description: string;
    ctaLabel?: string;
  }

  const {
    href,
    title,
    description,
    ctaLabel = "Check it out",
  } = defineProps<Props>();

  const route = useRoute();
</script>

<template>
  <section
    :class="[
      'group relative my-8 overflow-hidden rounded-sm border border-green-300/20',
      'bg-linear-to-br from-green-300/10 via-white/5 to-transparent p-6',
      'transition-all duration-300 hover:border-green-300/40',
      'hover:shadow-lg hover:shadow-green-300/5 md:p-8',
    ]"
  >
    <!-- Decorative background -->
    <div
      :class="[
        'pointer-events-none absolute -top-16 -right-16 size-48 rounded-full',
        'bg-green-300/10 opacity-50 blur-3xl transition-opacity duration-500',
        'group-hover:opacity-100',
      ]"
    />

    <div class="relative flex flex-col gap-5">
      <!-- Header -->
      <div class="flex items-center justify-between gap-3">
        <span
          :class="[
            'inline-flex items-center gap-2 rounded-full border border-green-300/20',
            'bg-green-300/10 px-3 py-1.5 text-xs font-medium text-green-300',
          ]"
        >
          <Icon name="mdi:creation" class="size-4" />
          Recommended
        </span>

        <span class="text-xs text-white/40">Affiliate link</span>
      </div>

      <!-- Content -->
      <div class="flex flex-col gap-2">
        <h3 class="text-xl font-semibold tracking-tight text-white">
          {{ title }}
        </h3>

        <p class="max-w-2xl text-sm leading-relaxed text-white/70">
          {{ description }}
        </p>
      </div>

      <Separator decorative class="h-px w-full bg-white/10" />

      <!-- Call to action -->
      <div
        class="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between"
      >
        <p class="text-xs leading-relaxed text-white/40">
          Your purchase may earn me a commission at no extra cost to you.
        </p>

        <a
          :href="href"
          target="_blank"
          rel="sponsored nofollow noopener noreferrer"
          data-umami-event="Affiliate Link Click"
          :data-umami-event-product="title"
          :data-umami-event-page="route.path"
          :class="[
            'inline-flex shrink-0 items-center justify-center gap-2 rounded-lg border',
            'border-green-300/30 bg-green-300/10 px-5 py-2.5 text-sm font-semibold',
            'text-green-300 transition-all duration-200 hover:border-green-300/50',
            'hover:bg-green-300/20 hover:shadow-md hover:shadow-green-300/10',
            'focus-visible:outline-2 focus-visible:outline-offset-4',
            'focus-visible:outline-green-300',
          ]"
        >
          {{ ctaLabel }}

          <Icon
            name="material-symbols:arrow-outward"
            :class="[
              'size-4 transition-transform duration-200',
              'group-hover:translate-x-0.5 group-hover:-translate-y-0.5',
            ]"
          />
        </a>
      </div>
    </div>
  </section>
</template>
