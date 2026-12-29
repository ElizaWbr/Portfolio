<template>
    <div class="navbar__bottom">
        <div class="navbar__bottom__arrows">
            <span class="mdi mdi-arrow-left d-flex align-center"></span>
            <span class="mdi mdi-arrow-right d-flex align-center"></span>
        </div>
        <div class="navbar__bottom__search">
            <span class="mdi mdi-magnify text-title pl-2 pr-2"></span>
            <v-card-text class="text-title simple-padding-top over-hide">
                ELIZA WEBER
            </v-card-text>
        </div>
        <div class="navbar__bottom__icons">
            <button v-if="userLoggedIn" @click="Logout()" class="mdi mdi-logout-variant signin__icons" :title="$t('logout')"></button>
            <router-link v-if="!userLoggedIn" to="/login" class="mdi mdi-login-variant signin__icons"
            :title="$t('already-registered')"></router-link>
            <router-link v-if="!userLoggedIn" to="/register" class="mdi mdi-account-plus-outline signin__icons"
            :title="$t('not-registered')"></router-link>
            <LocaleSwitcher />
        </div>
    </div>
</template>

<script>
import firebase from 'firebase/compat/app';
import LocaleSwitcher from '@/components/LocaleSwitcher.vue'
import { auth } from '@/main.js'

export default {
    components: {
        LocaleSwitcher
    },
    data: () => ({
        userLoggedIn: false,
    }),
    async mounted(){
        if(auth.currentUser === null){
            this.userLoggedIn = false;
        }else{
            this.userLoggedIn = true;
        }
    },
    methods: {
        Logout: function() {
            firebase.auth().signOut().then(() => {
                this.$router.replace('/login')
            })
        }
    }
}
</script>