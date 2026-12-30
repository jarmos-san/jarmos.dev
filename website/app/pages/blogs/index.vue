<script lang="ts" setup>
  import { Separator } from "reka-ui";

  import {
    queryCollection,
    useAsyncData,
    useRoute,
    useRuntimeConfig,
    useSeoMeta,
    computed,
  } from "#imports";

  const details = {
    description:
      "Writing on software, technology, and things I find interesting (especially " +
      "economics and finance).",
    title: "Blog",
  };

  const config = useRuntimeConfig();
  const image = `${config.public.baseURL}/icons/favicon.svg`;
  const route = useRoute();

  useSeoMeta({
    description: details.description,
    ogImage: image,
    ogUrl: config.public.baseURL + route.path,
    title: details.title,
    twitterCard: "summary",
    twitterImage: image,
  });

  // Fetch the list of blog posts
  const { data } = await useAsyncData(route.path, () =>
    queryCollection("content")
      .select(
        "path",
        "title",
        "timestamps",
        "description",
        "coverImage",
        "status",
        "readingTime",
      )
      .where("status", "=", "published")
      .all(),
  );

  const posts = computed(() =>
    data.value?.toSorted((firstTimestamp, secondTimestamp) => {
      const timeA = new Date(firstTimestamp.timestamps.publishedOn).getTime();
      const timeB = new Date(secondTimestamp.timestamps.publishedOn).getTime();
      return timeB - timeA;
    }),
  );
</script>

<template>
  <article class="mt-8 mb-12 px-5 md:px-16 lg:px-28 xl:px-56">
    <!-- Blog header -->
    <section
      :class="[
        'mb-6 rounded-sm border border-white/10 bg-white/5 p-8 backdrop-blur-md',
        'md:p-12 lg:p-14',
      ]"
    >
      <h1
        :class="[
          'mb-4 bg-linear-to-r from-[#b0fbbc] to-[#82f9a1] bg-clip-text text-3xl',
          'leading-tight font-bold text-transparent',
          '[text-shadow:0_0_1rem_rgba(131,249,162,0.3)] md:text-4xl lg:text-5xl',
        ]"
      >
        {{ details.title }}
      </h1>
      <p
        class="mt-4 max-w-3xl text-base leading-relaxed text-[#ecf8ff]/90 md:text-lg"
      >
        {{ details.description }}
      </p>
    </section>

    <!-- List of blogs -->
    <section class="rounded-sm border border-white/10 bg-white/5 p-4">
      <template v-for="(post, index) in posts" :key="post.path">
        <section
          :class="[
            'flex flex-col gap-2 text-white md:grid',
            'md:grid-cols-[120px_minmax(0,1fr)_auto] md:gap-6',
          ]"
        >
          <!-- Post details -->
          <NuxtLink
            :to="post.path"
            class="group flex min-w-0 flex-col gap-1 md:col-start-2 md:row-start-1"
          >
            <h2 class="font-semibold group-hover:text-green-200">
              {{ post.title }}
            </h2>

            <p class="max-w-2xl text-white/60">
              {{ post.description }}
            </p>
          </NuxtLink>

          <!-- Post metadata -->
          <div
            :class="[
              'flex items-center justify-between font-mono text-sm text-white/60',
              'md:contents',
            ]"
          >
            <time
              :datetime="post.timestamps.publishedOn"
              class="md:col-start-1 md:row-start-1"
            >
              {{
                new Date(post.timestamps.publishedOn).toLocaleDateString(
                  "en-GB",
                  {
                    month: "short",
                    day: "numeric",
                    year: "numeric",
                  },
                )
              }}
            </time>

            <span class="md:col-start-3 md:row-start-1 md:justify-self-end">
              {{ post.readingTime }}
              {{ post.readingTime === 1 ? "min" : "mins" }}
            </span>
          </div>
        </section>

        <!-- Render separator only between blogposts -->
        <Separator
          v-if="posts !== undefined && index !== posts.length - 1"
          decorative
          class="my-6 h-px w-full bg-white/10"
        />
      </template>
    </section>
  </article>
</template>
