<template>
    <div class="home__card__alone_container">
        <v-card class="default-padding home__card__maxwidth">
            <v-card-title class="color-purple-pink-degrade">{{ $t('gamespage-title') }}</v-card-title>
            <v-card-text>{{ $t('gamespage-desc') }} </v-card-text>
            <div class="d-flex align-center mx-auto pa-0" color="#181a1b" rounded="lg">
                <v-progress-linear :location="null" bg-color="#92aed9" color="#66bb6a" height="5" rounded class="ma-4"
                max="100" model-value="63"></v-progress-linear>
                <div class="ms-4 text-title-large">63%</div>
            </div> 
        </v-card>
        <v-card class="default-padding home__card__maxwidth">
            <v-card-title class="color-purple-pink-degrade">{{ $t('gamespage-gamedesign') }}</v-card-title>
            <div class="d-flex align-center mx-auto pa-0" color="#181a1b" rounded="lg">
                <v-progress-linear :location="null" bg-color="#92aed9" color="#66bb6a" height="5" rounded class="ml-4"
                max="100" model-value="100"></v-progress-linear>
                <div class="ms-4 text-title-large">100%</div>
            </div> 
            <v-divider class="mt-2 mb-3"></v-divider>
            <div class="finalpaper__card">
                <div class="finalpaper__card__left">
                    <v-card-text>{{ $t('gamespage-gamedesign-desc') }}</v-card-text>
                    <v-card-text>{{ $t('gamespage-gamedesign-finalproject') }}</v-card-text>
                    <v-card-text>{{ $t('gamespage-gamedesign-finalproject-2') }}</v-card-text>
                    <a :href="`${this.gddurl}`" target="_blank">
                        {{ $t('gamespage-gamedesign-finalproject-link') }}
                    </a>
                </div>
                <div class="finalpaper__card__right">
                    <v-card-text>
                        <a :href="`${this.gddurl}`" target="_blank">
                            <v-img src="../../../public/img/cover/games/ebac/GDD.png" alt="GDD PDF example" class="finalpaper__card__img">
                            </v-img>
                        </a>
                    </v-card-text>
                </div>
            </div>
        </v-card>
        <v-card class="default-padding home__card__maxwidth">
            <v-card-title class="color-purple-pink-degrade">{{ $t('gamespage-gamedev') }}</v-card-title>
            <div class="d-flex align-center mx-auto pa-0" color="#181a1b" rounded="lg">
                <v-progress-linear :location="null" bg-color="#92aed9" color="#66bb6a" height="5" rounded class="ml-4"
                max="100" model-value="40"></v-progress-linear>
                <div class="ms-4 text-title-large">40%</div>
            </div> 
            <v-divider class="mt-2 mb-3"></v-divider>
            <v-card-text>{{ $t('gamespage-gamedev-desc') }}</v-card-text>
            <v-card-text>{{ $t('gamespage-gamedev-examples') }}</v-card-text>
        </v-card>

        <div class="home__card__maxwidth">
            <v-row class="myprojects__row gameprojects__row">
            <v-col
            v-for="(project, index) in gamedevProjects"
            :key="index"
            cols="12" xs="12" sm="6" md="6" lg="6" xl="6"
            class="myprojects__col"
            >
                <v-card class="myprojects__card">
                    <v-card-title class="page__title pt-4">{{ project.title }}</v-card-title>
                    <v-card class="myprojects__card__link" elevation="8" rounded="lg">
                        <a :href="`${project.url}`" class="myprojects__card__image" target="_blank">
                            <v-img cover height="20vh" :src="`img/cover/games/ebac/${project.img}`" :alt="`${project.title} home`">
                            </v-img>
                        </a>
                        <v-btn :href="`${project.url}`" target="_blank" class="project-card-float-button" icon="mdi-open-in-new"></v-btn>
                    </v-card>
                    <div
                        v-for="(data, index) in project.about"
                        :key="index"
                    >
                        <v-card-text class="pb-0" v-if="data.title != ''"><b>{{ $t(data.title) }}</b></v-card-text>
                        <div v-if="data.topics != []">
                            <v-card-text
                                v-for="(topic, key) in data.topics"
                                :key="key"
                                class="pb-0"
                            >
                            <span style="color: #640abd;" class="mdi mdi-circle-medium"></span>
                            {{ $t(topic) }}
                            </v-card-text>
                        </div>
                        <v-card-text class="pb-0" v-if="data.desc != ''">
                            {{ $t(data.desc) }}
                        </v-card-text>
                    </div>
                </v-card>
            </v-col>
            </v-row>
        </div>
    </div>
</template>

<script>
export default {
    data: () => ({
        age: 18,
        gddurl: "https://drive.google.com/file/d/1Cm5zbwfqU5fzXacxnkYwx6BStI2UAkAr/view?usp=drive_link",
        gamedevProjects: [
            {
                title: "Pwing Pwong",
                img: "Pwing Pwong.png",
                url: "https://github.com/ElizaWbr/PwingPwong",
                about: [
                    {
                        title: "gamespage-gamedev-pwingpwong-title-1",
                        topics: [
                            "gamespage-gamedev-pwingpwong-topic-1-1",
                            "gamespage-gamedev-pwingpwong-topic-1-2",
                            "gamespage-gamedev-pwingpwong-topic-1-3"
                        ],
                        desc: ""
                    },
                    {
                        title: "gamespage-gamedev-pwingpwong-title-2",
                        topics: [],
                        desc: "gamespage-gamedev-pwingpwong-desc-2"
                    },
                    {
                        title: "gamespage-gamedev-pwingpwong-title-3",
                        topics: [],
                        desc: "gamespage-gamedev-pwingpwong-desc-3"
                    },
                    {
                        title: "gamespage-gamedev-pwingpwong-title-4",
                        topics: [
                            "gamespage-gamedev-pwingpwong-topic-4-1",
                            "gamespage-gamedev-pwingpwong-topic-4-2"
                        ],
                        desc: ""
                    },
                    {
                        title: "gamespage-gamedev-pwingpwong-title-5",
                        topics: [],
                        desc: "gamespage-gamedev-pwingpwong-desc-5"
                    },
                ],
            },
            {
                title: "Spells Range",
                img: "SpellsRange.png",
                url: "https://github.com/ElizaWbr/SpellsRange",
                about: [
                    {
                        title: "gamespage-gamedev-spellsrange-title-1",
                        topics: [],
                        desc: "gamespage-gamedev-spellsrange-desc-1"
                    },
                    {
                        title: "",
                        topics: [],
                        desc: "gamespage-gamedev-spellsrange-desc-2"
                    },
                ]
            }
            
        ]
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
