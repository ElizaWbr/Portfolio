<template>
    <!-- <BackSignInBar/> -->
    <HomePage v-if="$route.path === '/home'" />
    <ProfissionalPage v-if="$route.path === '/profissional'" />
    <GamesPage v-if="$route.path === '/games'" />
    <FinalPaper v-if="$route.path === '/finalpaper'" />
    <MyProjects v-if="$route.path === '/myprojects'" />
    <AboutMe v-if="$route.path === '/aboutme'" />
    <MyContacts v-if="$route.path === '/mycontacts'" />
    <UserAccount v-if="$route.path === '/useraccount'" />
</template>

<script>
// import BackSignInBar from '@/components/signin/BackSignInBar.vue'

import HomePage from '@/components/home/HomePage.vue'
import ProfissionalPage from '@/components/home/ProfissionalPage.vue'
import GamesPage from '@/components/home/GamesPage.vue'
import FinalPaper from '@/components/home/FinalPaper.vue'
import MyProjects from '@/components/home/MyProjects.vue' 
import AboutMe from '@/components/home/AboutMe.vue'
import MyContacts from '@/components/home/MyContacts.vue'
import UserAccount from '@/components/home/UserAccount.vue'

import '../assets/home/home.css'

export default {
    name: 'App',

    components: {
        // BackSignInBar,
        HomePage,
        ProfissionalPage,
        GamesPage,
        FinalPaper,
        MyProjects,
        AboutMe,
        MyContacts,
        UserAccount
    },

    data: () => ({

    }),
}
</script>

<style>

</style>