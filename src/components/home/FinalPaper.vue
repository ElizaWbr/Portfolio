<template>
    <div class="home__card__alone_container">
        <v-card class="finalpaper__card default-padding home__card__maxwidth">
            <div class="finalpaper__card__left">
                <v-card-title class="break-spaces color-purple-pink-degrade">
                    {{ $t('extensionist-title') }}
                </v-card-title>
                <v-card-text class="card__text-justify">
                    &nbsp; &nbsp; {{ $t('extensionist-text-one') }}
                    <br>
                    &nbsp; &nbsp; {{ $t('extensionist-text-two') }}
                    <br>
                    <a href="https://drive.google.com/file/d/16F3sYXCd1i3or7OXcDUy8hVT8thsNIhj/view?usp=sharing" target="_blank">
                        {{ $t('extensionist-link') }}
                    </a>
                    <br>
                </v-card-text>
            </div>
            <div class="finalpaper__card__right">
                <v-card-text>
                    <a href="https://questboard.freehosting.dev" target="_blank">
                        <v-img src="../../../public/img/cover/QuestBoard.png" alt="QuestBoard page" class="finalpaper__card__img">
                        </v-img>
                    </a>
                </v-card-text>
            </div>
        </v-card>
        <v-card class="finalpaper__card default-padding home__card__maxwidth">
            <div class="finalpaper__card__left">
                <v-card-title class="break-spaces color-purple-pink-degrade">
                    {{ $t('final-paper-title') }}
                </v-card-title>
                <v-card-text class="card__text-justify">
                    &nbsp; &nbsp; {{ $t('final-paper-text-one') }}
                    <br>
                    &nbsp; &nbsp; {{ $t('final-paper-text-two') }}
                    <br>
                    <a href="https://biblioteca.ifsul.edu.br/acervo/65389" target="_blank">
                        {{ $t('final-paper-link') }}
                    </a>
                    <br>
                </v-card-text>
            </div>
            <div class="finalpaper__card__right">
                <v-card-text>
                    <a href="https://elizawbr.github.io/sos-helper/" target="_blank">
                        <v-img src="../../../public/img/cover/SOSHelper.png" alt="SOSHelper login page" class="finalpaper__card__img">
                        </v-img>
                    </a>
                </v-card-text>
            </div>
        </v-card>
    </div>
</template>
