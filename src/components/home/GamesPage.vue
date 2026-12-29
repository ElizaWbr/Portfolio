<template>
    <v-card class="default-padding default-margin">
        <v-card-title>{{ $t('aboutme-professionalinfo') }}:</v-card-title>
        <v-divider></v-divider>
        <v-card-text class="card__text-justify">
        explicação ebac
        </v-card-text>
    </v-card>
    <v-card class="default-padding default-margin">
        gdd
    </v-card>
    <v-card class="default-padding default-margin">
        projetos
    </v-card>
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
