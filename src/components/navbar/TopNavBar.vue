<template>
    <div class="navbar__top">
        <div class="navbar__top__container">
            <div class="navbar__top__tabcomponent">
                <button @click="changetab(1)">
                    <TabComponent :title="$t('home-page')" icon="home" :tabselected="selectone" />
                </button>
                <button @click="changetab(2)">
                    <TabComponent :title="$t('profissional-page')" icon="account-tie" :tabselected="selecttwo" />
                </button>
                <button @click="changetab(3)">
                    <TabComponent :title="$t('games-page')" icon="controller-classic" :tabselected="selectthree" />
                </button>
                <button @click="changetab(4)">
                    <TabComponent :title="$t('about-me')" icon="head-heart" :tabselected="selectfour" />
                </button>
                <button @click="changetab(5)">
                    <TabComponent :title="$t('final-page')" icon="creation" :tabselected="selectfive" />
                </button>
                <button @click="changetab(6)">
                    <TabComponent :title="$t('projects')" icon="script-text" :tabselected="selectsix" />
                </button>
                <button @click="changetab(7)">
                    <TabComponent :title="$t('contact')" icon="phone" :tabselected="selectseven" />
                </button>
                <button @click="changetab(8)">
                    <TabComponent :title="$t('user-account')" icon="account" :tabselected="selecteight" />
                </button>
                <div class="navbar__top__fitempty"></div>
            </div>
        </div>
        <div class="navbar__top__icons">
            <span class="mdi mdi-window-minimize"></span>
            <span class="mdi mdi-window-restore"></span>
            <span class="mdi mdi-window-close"></span>
        </div>
    </div>
</template>
<script>
import TabComponent from './TabComponent.vue'

export default {
    components: {
        TabComponent
    },
    data: () => ({
        selectone: true,
        selecttwo: false,
        selectthree: false,
        selectfour: false,
        selectfive: false,
        selectsix: false,
        selectseven: false,
        selecteight: false
    }),
    watch: {
        '$route.path': {
            immediate: true,
            handler(route) {
                this.updateSelected(route);
            }
        }
    },
    methods: {
        updateSelected(route) {
            this.selectone = route === '/home'
            this.selecttwo = route === '/profissional'
            this.selectthree = route === '/games'
            this.selectfour = route === '/aboutme'
            this.selectfive = route === '/finalpaper'
            this.selectsix = route === '/myprojects'
            this.selectseven = route === '/mycontacts'
            this.selecteight = route === '/useraccount'
        },
        changetab(id) {
            const routes = {
                1: '/home',
                2: '/profissional',
                3: '/games',
                4: '/aboutme',
                5: '/finalpaper',
                6: '/myprojects',
                7: '/mycontacts',
                8: '/useraccount'
            }

            if (routes[id]) {
                this.$router.push(routes[id])
            }
        }
    }
}
</script>