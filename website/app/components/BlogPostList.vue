<script lang="ts" setup>
  import { Separator } from "reka-ui";

  interface BlogPost {
    path: string;
    title: string;
    description: string;
    timestamps: {
      publishedOn: string;
    };
    readingTime?: number;
  }

  interface Props {
    posts?: BlogPost[];
  }

  const props = defineProps<Props>();
</script>

<template>
  <section class="rounded-sm border border-white/10 bg-white/5 p-4">
    <template v-for="(post, index) in props.posts" :key="post.path">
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
        v-if="props.posts !== undefined && index !== props.posts.length - 1"
        decorative
        class="my-6 h-px w-full bg-white/10"
      />
    </template>
  </section>
</template>
