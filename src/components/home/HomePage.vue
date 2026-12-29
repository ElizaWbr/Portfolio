<template>
    <div class="home__card__alone_container">
        <div class="d-flex align-center flex-column home__card__maxwidth">
            <h1>
                Olá! 
            </h1>
            <h3>
                Eu me chamo Eliza Weber e este é o meu portifólio de programação.
            </h3>
            <h3>
                Aqui você vai encontrar meus projetos, meus estudos, minhas experiências e uma forma de conhecer quem eu sou.
            </h3>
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
        <h1>
            Projetos favoritos
        </h1>
        <h3>
            Conheça os meus projetos favoritos
        </h3>
        <div class="d-flex gap">
            <button @:click="changetabNew('/finalpaper')" class="d-flex align-center gap">
                <span class="pt-01">Conheça os destaques</span>
                <span class="mdi mdi-arrow-right d-flex align-center"></span>
            </button>
            <button @:click="changetabNew('/projects')" class="d-flex align-center gap">
                <span class="pt-01">Conheça os outros projetos</span>
                <span class="mdi mdi-arrow-right d-flex align-center"></span>
            </button>
        </div>
        <div class="home__card__maxwidth">
            <InfiniteCarousel :items="projects">
                <template #default="{ item }">
                    <v-card>
                        <v-img cover height="40vh" width="40vh" :src="`img/cover/${item.image}`" :alt="`${item.title} home`">
                        </v-img>
                    </v-card>
                </template>
            </InfiniteCarousel>
        </div>

        <v-card class="default-padding home__card__maxwidth">
            <v-card-title>{{ $t('aboutme-professionalinfo') }}:</v-card-title>
            <v-divider></v-divider>
            <v-card-text class="card__text-justify">
                <div class="d-flex justify-center flex-wrap gap mt-4 mb-4">
                    <div class="aboutme__languages" style="background-color: #ffcb2b;">PHP</div>
                    <div class="aboutme__languages" style="background-color: #f89820;">Java</div>
                    <div class="aboutme__languages" style="background-color: #f7df1e;">JavaScript</div>
                    <div class="aboutme__languages" style="background-color: #00758f;">MySQL</div>
                    <div class="aboutme__languages" style="background-color: #f06529;">HTML</div>
                    <div class="aboutme__languages" style="background-color: #2965f1;">CSS</div>

                    <div class="aboutme__languages" style="background-color: #42b883;">Python</div>
                    <div class="aboutme__languages" style="background-color: #61dbfb;">C#</div>
                    <div class="aboutme__languages" style="background-color: #5a29e4;">Unity</div>


                    <div class="aboutme__languages" style="background-color: #f5820d;">Vuejs</div>
                    <div class="aboutme__languages" style="background-color: #ffcb2b;">React</div>
                    <div class="aboutme__languages" style="background-color: #f89820;">Axios</div>
                    <div class="aboutme__languages" style="background-color: #f7df1e;">Firebase</div>
                </div>
                <br>
                <v-divider></v-divider>
                <v-card-title>
                    {{ $t('aboutme-certificates') }}:
                </v-card-title>
                <a href="https://drive.google.com/file/d/1U-UdwN4OVHCBWY-eG7LXNqtiy7mZeb0M/view?usp=sharing">
                    {{ $t('aboutme-certificates-toefl') }}</a>
                <br>
                <a href="https://drive.google.com/file/d/1ocaiUS0PmlXyd3do89znFiER8KRc5sxE/view?usp=sharing">
                    {{ $t('aboutme-certificates-obi') }}</a>
                <br>
                <a href="https://drive.google.com/file/d/1uoeDbmBN1OVw9R6G3C0JrUYffydaXs1z/view?usp=sharing">
                    {{ $t('aboutme-certificates-math-art') }}</a>
                <br>
                <a href="https://drive.google.com/file/d/1D3SE9Tety0uTXJPNEXEtyKi6e3S_RdK8/view?usp=sharing">
                    {{ $t('aboutme-certificates-vice') }}</a>
                <br>
                <a href="https://drive.google.com/file/d/1l3Mm7VW4AMH45mm3q6gQlA8hgK4hFz-_/view?usp=sharing">
                    {{ $t('aboutme-certificates-intern') }}</a>
                <br>
                <a href="https://drive.google.com/file/d/1hAVhRaK_rhi0sN4wzYMLJ-ShOrGQRhyf/view?usp=sharing">
                    {{ $t('aboutme-certificates-softblue') }}</a>
                <br>
                <a href="https://drive.google.com/file/d/1tQRcE_WR5g3de5Nba9-WxAaVV9O_hROW/view?usp=sharing">
                    {{ $t('aboutme-certificates-fullstack-journey') }}</a>
            </v-card-text>


        </v-card>
        <v-card class="default-padding home__card__maxwidth">
            <v-card-title>
                {{ $t('aboutme-personalinfo') }}:
            </v-card-title>
            <v-divider></v-divider>
            <v-card-text class="card__text-justify">
                {{ $t('aboutme-text-three') }}
                <br>
                <br>
                {{ $t('aboutme-text-four') }}
                <br>
                <br>
                {{ $t('aboutme-instagram') }} <a href="https://www.instagram.com/eliza.wbr/">Instagram</a>.
            </v-card-text>
        </v-card>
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
        projects: [
            {title: "Quest Board", image: "QuestBoard.png"},
            {title: "SOS Helper", image: "SOSHelper.png"},
            {title: "Gok ta mutado", image: "goktamutado.png"},
            {title: "Sapinho Pescador", image: "FishingFrogPY.png"},
            {title: "AffList", image: "afflist.png"},
            {title: "FilmArea", image: "filmarea.png"},
            {title: "Cookie", image: "cookie.png"}
        ],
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
        // this.projects = [
        //     {
        //         title: "final-page",
        //         icon: "monitor-shimmer",
        //         "total": 2,
        //         "description": "",
        //         "languages": {
        //             JavaScript: 2,
        //             Vue: 1, 
        //             PHP: 1,
        //         }
        //     },
        //     {
        //         title: "projects",
        //         icon: "monitor-dashboard",
        //         "description": "",
        //         "total": 12,
        //         "languages": {
        //             JavaScript: 6,
        //             React: 4,
        //             Vue: 1, 
        //             PHP: 1,
        //             Python: 1,
        //             Java: 1
        //         }
        //     }
        // ];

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
