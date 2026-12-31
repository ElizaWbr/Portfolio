<template>
    <div class="home__card__alone_container">
        <v-card class="default-padding default-margin home__card__alone ">
            <v-card-title class="color-purple-pink-degrade">{{ $t('aboutmenow-greet') }}</v-card-title>
            <v-divider></v-divider>
            <v-card-text class="card__text-justify">
                {{ $t('aboutmenow-1') }}
                <br>
                <br>
                {{ $t('aboutmenow-2') }}
                <br>
                <br>
                {{ $t('aboutmenow-3') }}
                <br>
                <br>
                {{ $t('aboutmenow-4') }}
                <br>
                <br>
                {{ $t('aboutmenow-5') }}
                <br>
                <br>
                {{ $t('aboutmenow-6') }}
            </v-card-text>
        </v-card>

        <v-card class="default-padding default-margin home__card__alone">
            <v-card-title class="color-purple-pink-degrade">{{ $t('aboutmefun-greet') }}</v-card-title>
            <v-divider></v-divider>
            <v-card-text class="card__text-justify">
                {{ $t('aboutmefun') }}
                <br>
                <!-- <v-divider></v-divider> -->
                <!-- Music -->
                <v-card-title class="pl-0 pt-6">
                    <span style="color: #640abd;" class="mdi mdi-circle-medium"></span>
                    {{ $t('aboutmefun-music-greet') }}
                </v-card-title>
                {{ $t('aboutmefun-music-1') }}
                <br>
                <br>
                {{ $t('aboutmefun-music-2') }}
                <br>
                <br>
                {{ $t('aboutmefun-music-3') }}
                <br>
                <br>
                {{ $t('aboutmefun-music-4') }}
                <br>
                <!-- <v-divider></v-divider> -->
                <!-- Dance -->
                <v-card-title class="pl-0 pt-6">
                    <span style="color: #640abd;" class="mdi mdi-circle-medium"></span>
                    {{ $t('aboutmefun-dance-greet') }}
                </v-card-title>
                {{ $t('aboutmefun-dance-1') }}
                <br>
                <br>
                {{ $t('aboutmefun-dance-2') }}
                <br>
                <br>
                {{ $t('aboutmefun-dance-3') }}
                <br>
                <br>
                {{ $t('aboutmefun-dance-4') }}
                <br>
                <!-- <v-divider></v-divider> -->
                <!-- Code -->
                <v-card-title class="pl-0 pt-6">
                    <span style="color: #640abd;" class="mdi mdi-circle-medium"></span>
                    {{ $t('aboutmefun-code-greet') }}
                </v-card-title>
                {{ $t('aboutmefun-code-1') }}
                <br>
                <br>
                {{ $t('aboutmefun-code-2') }}
                <br>
                <br>
                {{ $t('aboutmefun-code-3') }}
                <br>
                <br>
                {{ $t('aboutmefun-code-4') }}
                <br>
                <br>
                {{ $t('aboutmefun-code-5') }}
            </v-card-text>
        </v-card>
    </div>
</template>

<script>
export default {
    data: () => ({
        age: 18,
    }),
    mounted() {
        const date = new Date();
        const today = date.getDate();
        const currentMonth = date.getMonth() + 1;
        const currentYear = date.getFullYear();

        if (currentMonth < 7) {
            this.age = currentYear - 2004 - 1;
            console.log(this.age)
        } else if (currentMonth === 7 && today < 9) {
            this.age = currentYear - 2004 - 1;
            console.log(this.age)
        } else {
            this.age = currentYear - 2004;
            console.log(this.age)
        }
    }
}
</script>
