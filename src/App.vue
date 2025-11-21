<script setup>
import { ref } from 'vue'
import HomePage from './pages/HomePage.vue'
import CategoryPage from './pages/CategoryPage.vue'
import PublishPage from './pages/PublishPage.vue'
import MinePage from './pages/MinePage.vue'

const currentTab = ref('home')

const pagesMap = {
  home: HomePage,
  category: CategoryPage,
  publish: PublishPage,
  mine: MinePage
}
</script>

<template>
  <div class="app-shell">
    <!-- ヘッダー -->
    <header class="app-header">
      お得なおすすめ
    </header>

    <!-- ページ表示 -->
    <main class="app-content">
      <component :is="pagesMap[currentTab]" />
    </main>

    <!-- フッター -->
    <nav class="app-tabbar">
      <div
        class="app-tab-item"
        :class="{ active: currentTab === 'home' }"
        @click="currentTab = 'home'"
      >
        <span class="icon">🏠</span>
        <span>ホーム</span>
      </div>

      <div
        class="app-tab-item"
        :class="{ active: currentTab === 'category' }"
        @click="currentTab = 'category'"
      >
        <span class="icon">⬛</span>
        <span>カテゴリー</span>
      </div>

      <div
        class="app-tab-item"
        :class="{ active: currentTab === 'publish' }"
        @click="currentTab = 'publish'"
      >
        <span class="icon">⬆️</span>
        <span>投稿</span>
      </div>

      <div
        class="app-tab-item"
        :class="{ active: currentTab === 'mine' }"
        @click="currentTab = 'mine'"
      >
        <span class="icon">🙂</span>
        <span>マイページ</span>
      </div>
    </nav>
  </div>
</template>

<style>
/* 全体レイアウト */
.app-shell {
  width: 375px;
  height: 100vh;
  margin: 0 auto;
  background-color: #fff;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* ヘッダー */
.app-header {
  height: 48px;
  background-color: #f54d31;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 16px;
}

/* ページ内容 */
.app-content {
  flex: 1;
  overflow-y: auto;
  background-color: #f5f5f5;
}

/* フッターのタブバー */
.app-tabbar {
  height: 56px;
  border-top: 1px solid #eee;
  display: flex;
  background-color: #fff;
}

.app-tab-item {
  flex: 1;
  text-align: center;
  font-size: 12px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #666;
  cursor: pointer;
}

.app-tab-item .icon {
  font-size: 18px;
  margin-bottom: 2px;
}

.app-tab-item.active {
  color: #f54d31;
}
</style>
