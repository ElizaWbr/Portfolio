<template>
    <div class="home__card__alone_container">
        <v-card class="profissional__card">
            <h1 class="text-center color-purple-pink-degrade">
                {{ $t("profissional-job-name")}}
            </h1>
            <v-divider class="mt-1 mb-3"></v-divider>
            <div class="profissional__card__columns gap">
                <v-card class="profissional__card__columns__image">
                    <v-icon icon="mdi-account-tie" class="big color-purple-pink-degrade"></v-icon>
                </v-card>
                <!-- <v-divider inset vertical></v-divider> -->
                <div class="profissional__card__columns__data">
                    <v-card-subtitle class="pl-0">{{ $t("profissional-job-company")}}</v-card-subtitle>
                    <v-card-subtitle class="pl-0">{{ $t("profissional-job-location")}}</v-card-subtitle>
                    <v-card-subtitle class="pl-0">{{ $t("profissional-job-model")}}</v-card-subtitle>
                    <v-card-subtitle class="pl-0">{{ $t("profissional-job-start")}}</v-card-subtitle>
                </div>
            </div>
            <v-divider class="mt-3 mb-3"></v-divider>
            <div class="d-flex half-gap flex-wrap justify-center">
                <!-- Languages -->
                <v-chip prepend-icon="mdi-language-php" color="purple">PHP</v-chip>
                <v-chip prepend-icon="mdi-language-html5" color="orange-darken-2">HTML</v-chip>
                <v-chip prepend-icon="mdi-language-css3" color="blue">CSS</v-chip>
                <v-chip prepend-icon="mdi-language-javascript" color="yellow-darken-2">Jquery</v-chip>
                <!-- Tools -->
                <v-chip prepend-icon="mdi-wordpress" color="indigo-accent-3">WordPress</v-chip>
                <v-chip prepend-icon="mdi-cart" color="deep-purple-accent-4">WooCommerce</v-chip>
                <v-chip prepend-icon="mdi-aws" color="deep-orange-accent-3">AWS</v-chip>
                <v-chip prepend-icon="mdi-api" color="teal-accent-3">Shippo</v-chip>
                <v-chip prepend-icon="mdi-gitlab" color="orange-darken-4">GitLab</v-chip>
                <v-chip prepend-icon="mdi-microsoft-teams" color="light-blue-darken-4">Teams</v-chip>
            </div>
        </v-card>
        <v-card class="profissional__card">
            <v-card-title>
                {{ $t("profissional-job-details")}}
            </v-card-title>
            <v-divider class="mt-1 mb-3"></v-divider>
            <v-card-text class="pb-0">{{ $t("profissional-job-details-1")}}</v-card-text>
            <v-card-text class="pb-0">{{ $t("profissional-job-details-2")}}</v-card-text>
            <v-card-text class="pb-0">{{ $t("profissional-job-details-3")}}</v-card-text>
            <v-card-text class="pb-0">{{ $t("profissional-job-details-4")}}</v-card-text>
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
