<script>
export default {
    data() {
        return { //  Varribles here
            bool: true // MainText renders, becose varrible 'bool' is true.
        }
    }
}
</script>

<template>
<h1 class="MainText" v-if="bool = true">Website Main Text</h1>
</template>

<style>


.MainText {
    color: white;
}
</style>