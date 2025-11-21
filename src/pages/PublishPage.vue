<script setup>
import { reactive } from 'vue'

const form = reactive({
  title: '',
  cover: null,
  banner: null,
  category: '',
  brand: '',
  link: '',
  count: 1,
  price: 0
})

const submit = () => {
  alert('投稿データ：\n' + JSON.stringify(form, null, 2))
}
</script>

<template>
  <div class="page-publish">
    <div class="card">
      <h2 class="card-title">商品情報</h2>

      <div class="form-item">
        <label>商品名</label>
        <input v-model="form.title" placeholder="商品名を入力" />
      </div>

      <div class="form-item">
        <label>商品画像</label>
        <div class="upload-box">＋</div>
      </div>

      <div class="form-item">
        <label>スライダー画像</label>
        <div class="upload-box">＋</div>
      </div>

      <div class="form-item">
        <label>カテゴリー</label>
        <select v-model="form.category">
          <option value="">選択してください</option>
          <option value="1">カテゴリー1</option>
          <option value="2">カテゴリー2</option>
        </select>
      </div>

      <div class="form-item">
        <label>ブランド</label>
        <input v-model="form.brand" placeholder="ブランド名" />
      </div>

      <div class="form-item">
        <label>商品リンク</label>
        <input v-model="form.link" placeholder="リンクを入力" />
      </div>

      <div class="form-item">
        <label>数量</label>
        <div class="number-box">
          <button @click="form.count > 1 && form.count--">-</button>
          <span>{{ form.count }}</span>
          <button @click="form.count++">+</button>
        </div>
      </div>

      <div class="form-item">
        <label>価格</label>
        <div class="number-box">
          <button @click="form.price > 0 && form.price--">-</button>
          <span>{{ form.price }}</span>
          <button @click="form.price++">+</button>
        </div>
      </div>

      <button class="submit-btn" @click="submit">投稿する</button>
    </div>
  </div>
</template>

<style scoped>
.page-publish {
  background-color: #f5f5f5;
  padding: 12px;
}

.card {
  background-color: #fff;
  border-radius: 8px;
  padding: 16px;
}

.card-title {
  font-size: 18px;
  margin-bottom: 16px;
}

.form-item {
  margin-bottom: 12px;
}

label {
  display: block;
  margin-bottom: 4px;
}

input,
select {
  width: 100%;
  height: 36px;
  border: 1px solid #eee;
  border-radius: 4px;
  padding: 0 8px;
}

.upload-box {
  width: 60px;
  height: 60px;
  border: 1px dashed #ccc;
  border-radius: 4px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 32px;
  color: #aaa;
}

.number-box {
  display: inline-flex;
  align-items: center;
  border: 1px solid #eee;
  border-radius: 4px;
}
.number-box button {
  width: 32px;
  height: 32px;
  border: none;
  background: #f0f0f0;
}
.number-box span {
  padding: 0 12px;
}

.submit-btn {
  width: 100%;
  height: 40px;
  background-color: #f54d31;
  color: #fff;
  border: none;
  border-radius: 20px;
}
</style>
