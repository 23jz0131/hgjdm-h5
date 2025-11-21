<template>
  <div class="page-category">
    <div class="search-bar">
      <input type="text" placeholder="お得情報を検索" />
    </div>

    <div class="empty-tip">
      カテゴリー情報はありません
    </div>
  </div>
</template>

<style scoped>
.page-category {
  background-color: #f5f5f5;
}

.search-bar {
  background-color: #fff;
  padding: 8px 12px;
}

.search-bar input {
  width: 100%;
  background-color: #f5f5f5;
  border-radius: 16px;
  border: none;
  height: 34px;
  padding: 0 12px;
}

.empty-tip {
  text-align: center;
  padding: 40px 0;
  color: #999;
}
</style>
