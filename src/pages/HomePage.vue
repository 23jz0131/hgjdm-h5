<script setup>
const bannerList = [
  {
    id: 1,
    title: '618 関節の健康を守る',
    desc: '特価セール、1本214元から',
    img: 'https://via.placeholder.com/350x140'
  }
]

const goodsList = [
  { id: 1, title: '商品サンプル 1', price: 199 },
  { id: 2, title: '商品サンプル 2', price: 299 }
]
</script>

<template>
  <div class="page-home">
    <!-- バナー -->
    <div class="banner-wrapper">
      <div v-for="b in bannerList" :key="b.id" class="banner-item">
        <img :src="b.img" alt="" />
        <div class="banner-text">
          <h3>{{ b.title }}</h3>
          <p>{{ b.desc }}</p>
          <button>今すぐ見る</button>
        </div>
      </div>

      <div class="banner-dots">
        <span class="dot active"></span>
        <span class="dot"></span>
        <span class="dot"></span>
      </div>
    </div>

    <!-- 検索バー -->
    <div class="search-bar">
      <input type="text" placeholder="お得情報を検索" />
    </div>

    <!-- 商品リスト -->
    <div class="goods-list">
      <div class="goods-item" v-for="g in goodsList" :key="g.id">
        <div class="goods-thumb"></div>
        <div class="goods-info">
          <div class="title">{{ g.title }}</div>
          <div class="price">￥{{ g.price }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.page-home {
  padding-bottom: 10px;
}

/* バナー */
.banner-item img {
  width: 100%;
}

.banner-text {
  position: absolute;
  left: 16px;
  top: 20px;
  color: #fff;
}
.banner-text button {
  border: none;
  padding: 4px 10px;
  border-radius: 12px;
}
.banner-dots {
  position: absolute;
  bottom: 10px;
  left: 50%;
  transform: translateX(-50%);
}
.banner-dots .dot {
  width: 6px;
  height: 6px;
  background-color: #ddd;
  border-radius: 50%;
  display: inline-block;
  margin: 0 3px;
}
.banner-dots .dot.active {
  background-color: #fff;
}

/* 検索バー */
.search-bar {
  padding: 8px 12px;
  background-color: #fff;
}
.search-bar input {
  width: 100%;
  background-color: #f5f5f5;
  border-radius: 16px;
  height: 34px;
  border: none;
  padding: 0 12px;
}

/* 商品リスト */
.goods-list {
  background-color: #fff;
  margin-top: 8px;
}
.goods-item {
  display: flex;
  padding: 12px;
  border-bottom: 1px solid #eee;
}
.goods-thumb {
  width: 70px;
  height: 70px;
  background-color: #eee;
  border-radius: 6px;
  margin-right: 12px;
}
.title {
  font-size: 14px;
  margin-bottom: 6px;
}
.price {
  color: #f54d31;
  font-weight: bold;
}
</style>
