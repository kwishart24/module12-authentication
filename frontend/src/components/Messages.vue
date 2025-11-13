<template>
    <div>
        <h1>Messages</h1>
        <ul v-for="message in messages" @click="">
            <li class="zoom-text">{{message}}</li>
        </ul>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                messages: ["hello", "hi", "its working"]
            };
        }
    };
</script>