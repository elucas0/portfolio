<script setup lang="ts">
import { inject, ref, onMounted, Ref } from "vue";
import { Project } from "./ProjectsCarousel.vue";

const dialogRef: any = inject("dialogRef");

const params: Ref<Project> = ref({
  title: "Unnamed Project",
  description: "No description available",
  status: "Unknown",
});
const showImage = ref(false);
const imageUrl = ref<string>();

onMounted(() => {
  if (dialogRef?.value?.data?.project) {
    params.value = dialogRef.value.data.project;
  }
  showImage.value = dialogRef?.value?.data?.showImage ?? false;
  imageUrl.value = dialogRef?.value?.data?.imageUrl;
});
</script>

<template>
  <img
    v-if="showImage && imageUrl"
    :src="imageUrl"
    :alt="params.title"
    class="mx-auto max-h-[75vh] max-w-full object-contain"
  />
  <div v-if="!showImage" class="flex gap-3 align-baseline">
    <p class="text-gray-600 dark:text-gray-300">
      {{ params.description }}
    </p>
  </div>
  <div v-if="!showImage && params.demo" class="mt-4">
    <iframe
      :src="params.demo"
      class="w-full border border-gray-300 rounded-md h-96"
      title="Project Demo"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
    >
    </iframe>
  </div>
</template>
