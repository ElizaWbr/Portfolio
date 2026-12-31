<template>
    <div class="home__card__alone_container">
        <div class="home__card__fullbackground closer-to-top">
            <div class="home__card__maxwidth">
                <h3>
                    <span class="color-purple-pink-degrade">{{ $t("homepage-the-greet")}}</span> {{ $t("homepage-the-greet-text")}}
                </h3>
                <v-card-subtitle class="pa-0 break-spaces">{{ $t("homepage-the-greet-desc")}}</v-card-subtitle>
            </div>
        </div>
        <!-- Informations about school, graduation, work and game dev course -->
        <v-row class="homepage__informations__row">
            <v-col
            v-for="(information, index) in informations"
            :key="index"
            cols="12" xs="12" sm="6" md="6" lg="6" xl="3"
            class="homepage__informations__col"
            >
                <v-card class="homepage__informations__cards">
                    <i :class="`mdi mdi-${information.icon} big`"></i>
                    <div class="homepage__informations__cards__content">
                        <v-card-title>
                            {{ $t(information.title) }}
                        </v-card-title>
                        <v-card-subtitle v-if="information.description != ''">
                            {{ $t(information.description) }}
                        </v-card-subtitle>
                        <v-card-subtitle v-if="information.subdescription != ''">
                            {{ $t(information.subdescription) }}
                        </v-card-subtitle>
                        <v-card-text class="pa-0">
                        <div
                            v-if="information.percent > 0"
                            class="d-flex align-center mx-auto pa-0"
                            color="#181a1b"
                            rounded="lg"
                        >
                            <br>
                            <v-progress-linear
                            :location="null"
                            bg-color="#92aed9"
                            color="#66bb6a"
                            height="5"
                            max="100"
                            :model-value="`${information.percent}`"
                            rounded
                            ></v-progress-linear>

                            <div class="ms-4 text-title-large">{{information.percent}}%</div>
                        </div> 
                        </v-card-text>
                        <v-card-actions v-if="information.url != ''" class="pa-0">
                            <button @:click="changetabNew(information.url)" class="d-flex align-center gap">
                                <span class="pt-01">{{ $t(information.seeMore) }}</span>
                                <span class="mdi mdi-arrow-right d-flex align-center"></span>
                            </button>
                        </v-card-actions>
                    </div>
                </v-card>
            </v-col>
        </v-row>
        <!-- Informations about my projects -->
        <div class="home__card__fullbackground closer-to-bottom">
            <h1 class="color-purple-pink-degrade">{{ $t("projects-favorites-title") }}</h1>
            <v-card-title class="break-spaces text-center">{{ $t("projects-favorites-desc") }}</v-card-title>   
            
            <div class="home__card__maxwidth">
                <InfiniteCarousel :items="projects">
                    <template #default="{ item }">
                        <v-card class="project-card">
                            <v-img
                                cover
                                class="home__card__item__image"
                                aspect-ratio="1.4"
                                width="100%"
                                :src="`img/cover/${item.image}`"
                                :alt="`${item.title} home`"
                            />
                            <v-btn :href="`${item.url}`" target="_blank" class="project-card-float-button" icon="mdi-open-in-new"></v-btn>
                            <v-card class="home__card__bottom__part">
                                <v-card-title class="pb-0">{{ $t(item.title) }}</v-card-title>
                                <v-card-subtitle class="pb-3 pt-0">{{ $t(item.desc) }}</v-card-subtitle>

                                <div class="d-flex half-gap pt-0 pa-4 flex-wrap">
                                    <div
                                        v-for="(data, lang) in item.langs"
                                        :key="lang"
                                    >
                                        <v-chip
                                            :color="data.color"
                                            :prepend-icon="data.icon"
                                        >
                                            <span class="pt-1">{{ lang }}</span>
                                        </v-chip>
                                    </div>
                                </div>
                            </v-card>
                        </v-card>
                    </template>
                </InfiniteCarousel>
            </div>
            <!-- <div class="d-flex half-gap">
                <v-btn @:click="changetabNew('/finalpaper')" prepend-icon="mdi-creation" append-icon="mdi-creation" rounded='true' class="color-purple-pink-degrade">
                    <span class="pt-01">{{ $t("projects-favorites-know-highlights") }}</span>
                </v-btn>
                <v-btn @:click="changetabNew('/myprojects')" rounded='true' variant='text'>
                    <span class="pt-01">{{ $t("projects-favorites-know-projects") }}</span>
                </v-btn>
            </div> -->
        </div>
    </div>
</template>

<script>

import InfiniteCarousel from '@/components/InfiniteCarousel.vue'

export default {
    components: {
        InfiniteCarousel
    },
    data: () => ({
        age: 18,
        informations: [],
        javascript: {color: "yellow-darken-2", icon: "mdi-language-javascript"},
        php: {color: "purple", icon: "mdi-language-php"},
        css: {color: "blue", icon: "mdi-language-css3"},
        html: {color: "orange-darken-2", icon: "mdi-language-html5"},
        react: {color: "cyan", icon: "mdi-react"},
        vue: {color: "green", icon: "mdi-vuejs"},
        python: {color: "blue-darken-4", icon: "mdi-language-python"},
        unity: {color: "black", icon: "mdi-unity"},
        csharp: {color: "purple-darken-3", icon: "mdi-language-csharp"},
        projects: []
    }),
    mounted() {
        /* Informations about school, graduation, work and game dev course */
        this.informations = [
            {
                title: "homepage-current-work", 
                description: "homepage-current-work-desc",
                subdescription: "homepage-current-work-subdesc",
                seeMore: "homepage-helpers-see-more",
                icon: "account-tie", 
                url: "/profissional",
                percent: 0
            },
            {
                title: "homepage-tech",
                description: "homepage-tech-desc",
                subdescription: "homepage-tech-subdesc",
                seeMore: "homepage-helpers-see-projects",
                icon: "book-education", 
                url: "/projects",
                percent: 100
            },
            {
                title: "homepage-software", 
                description: "homepage-software-desc",
                subdescription: "homepage-software-subdesc",
                seeMore: "homepage-helpers-see-projects",
                icon: "school", 
                url: "/projects",
                percent: 75
            },
            {
                title: "homepage-games", 
                description: "homepage-games-desc",
                subdescription: "homepage-games-subdesc",
                seeMore: "homepage-helpers-see-more",
                icon: "controller-classic", 
                url: "/games",
                percent: 63
            },

            // {title: "Projetos", start: "", end: "", amount: 2, percent: 0, icon: "star-four-points", url: "/finalpaper", tab: 4},
            // {title: "Projetos", start: "", end: "", amount: 11, percent: 0, icon: "script-text", url: "/myprojects", tab: 5}
        ];

        /* Informations about my projects */
        this.projects = [
            {
                title: "projects-questboard-name", desc: "projects-questboard-desc", 
                image: "QuestBoard.png", url: "https://questboard.freehosting.dev", 
                langs: {JavaScript: this.javascript, PHP: this.php, CSS: this.css}
            },
            {
                title: "projects-soshelper-name", desc: "projects-soshelper-desc", 
                image: "SOSHelper.png", url: "https://elizawbr.github.io/sos-helper/", 
                langs: {Vue: this.vue}
            },
            {
                title: "projects-pwingpwong-name", desc: "projects-pwingpwong-desc", 
                image: "games/ebac/Pwing Pwong.png", url: "https://github.com/ElizaWbr/PwingPwong", 
                langs: {Unity: this.unity, C: this.csharp}
            },
            {
                title: "projects-gokismuted-name", desc: "projects-gokismuted-desc", 
                image: "goktamutado.png", url: "https://elizawbr.github.io/goktamutado", 
                langs: {JavaScript: this.javascript,  HTML: this.html, CSS: this.css}
            },
            {
                title: "projects-fishingfrog-name", desc: "projects-fishingfrog-desc", 
                image: "FishingFrogPY.png", url: "https://github.com/ElizaWbr/fishing-frog", 
                langs: {Python: this.python}
            },
            {
                title: "projects-afflist-name", desc: "projects-afflist-desc", 
                image: "afflist.png", url: "https://afflist-react-firebase.netlify.app", 
                langs: {React: this.react}
            },
            {
                title: "projects-filmarea-name", desc: "projects-filmarea-desc", 
                image: "filmarea.png", url: "https://filmarea-react-project.netlify.app", 
                langs: {React: this.react}
            },
            {
                title: "projects-cookie-name", desc: "projects-cookie-desc", 
                image: "cookie.png", url: "https://elizawbr.github.io/cookie-da-sorte", 
                langs: {React: this.react}
            }
        ];

        /*
        quantidade: 20
        porcentagem de linguagem: 10/20 vue, 5/20 html
        botões
        icon monitor-dashboard 

        */
    },
    methods: {
        changetabNew(id) {
            this.$router.push(id);
        }
    }
}
</script>
