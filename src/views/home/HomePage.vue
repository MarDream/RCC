<template>
    <div class="home-page">
        <img src="../assets/images/2.png" class="logo">
        <img :src="imgsrc" class="img-car">" alt="">
        <HelloWorld msg="Hello Vue 3 + TypeScript + Vite" />
    </div>
</template>

<script>
import HelloWorld from '@/components/HelloWorld.vue'
export default {
    name: 'HomePage',
    data() {
        return {
            imgsrc: require('assets/images/empty-car.png')
        }
    },
    components: {
        HelloWorld
    }
}
</script>

<style lang="scss" scoped>
.home-page {
    width: 100%;
    height: 100%;
    background-color: #f5f5f5;
}
</style>