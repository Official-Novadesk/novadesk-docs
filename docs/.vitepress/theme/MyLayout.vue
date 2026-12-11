<script setup>
import DefaultTheme from 'vitepress/theme';
import { MediumZoom } from 'vitepress-component-medium-zoom';
import 'vitepress-component-medium-zoom/style.css';
import BackToTop from './components/BackToTop.vue';

const { Layout } = DefaultTheme;
</script>

<template>
  <Layout>...</Layout>
  <!-- Use here -->
  <MediumZoom />
  <BackToTop />
</template>