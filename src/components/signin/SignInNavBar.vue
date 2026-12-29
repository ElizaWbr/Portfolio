<template>
    <div class="signin__navBar">
        <div class="signin__navBar__arrows">
            <span class="mdi mdi-arrow-left d-flex align-center"></span>
            <span class="mdi mdi-arrow-right d-flex align-center"></span>
        </div>
        <div class="navbar__bottom__search">
            <span class="mdi mdi-magnify text-title pl-2 pr-2"></span>
            <v-card-text class="text-title simple-padding-only-top over-hide">
                ELIZA WEBER
            </v-card-text>
        </div>
        <div class="signin__navBar__icons">
            <router-link to="/login" class="mdi mdi-login-variant signin__icons"
                :title="$t('already-registered')"></router-link>
            <router-link to="/register" class="mdi mdi-account-plus-outline signin__icons"
                :title="$t('not-registered')"></router-link>
            <router-link to="/resetpassword" class="mdi mdi-lock-question signin__icons"
                :title="$t('forgot-password')"></router-link>
            <LocaleSwitcher />
        </div>
    </div>
</template>

<script>
import LocaleSwitcher from '@/components/LocaleSwitcher.vue'

export default {
    components: {
        LocaleSwitcher
    },
    data: () => ({
        items: [
            { id: 'pt-br', title: 'Português', icon: 'mdi-phone' },
            { id: 'en', title: 'English', icon: 'mdi-phone' }
        ]
    }),
}
</script>