<script lang="ts" setup>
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
    <BlogPostList :posts="posts" />
  </article>
</template>
