<template>
  <div class="page-mine">
    <div class="avatar-circle">
      <span>👤</span>
    </div>

    <button class="login-btn">ワンタッチログイン</button>

    <p class="tip">ログインすると、より多くの機能を利用できます</p>
  </div>
</template>

<style scoped>
.page-mine {
  background-color: #f5f5f5;
  height: 100%;
  padding-top: 80px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.avatar-circle {
  width: 80px;
  height: 80px;
  border-radius: 50%;
  background-color: #ddd;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  margin-bottom: 20px;
}

.login-btn {
  width: 70%;
  height: 40px;
  background-color: #f54d31;
  color: #fff;
  border: none;
  border-radius: 20px;
  font-size: 15px;
}

.tip {
  color: #999;
  margin-top: 10px;
  font-size: 12px;
}
</style>
