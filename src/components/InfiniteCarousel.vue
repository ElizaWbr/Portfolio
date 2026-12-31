
<template>
    <div
        class="infinite-carousel"
        @mouseenter="paused = true"
        @mouseleave="paused = false"
    >
        <button
            class="carousel-arrow carousel-arrow--left"
            aria-label="Voltar"
            @click="move(-1)"
        >
            <v-icon icon="mdi-chevron-left" />
        </button>

        <div class="infinite-carousel__viewport">
            <div
                ref="track"
                class="infinite-carousel__track"
                :style="{
                    transform: `translateX(-${position}px)`,
                    transition: transitioning
                        ? 'transform 0.4s ease'
                        : 'none'
                }"
                @transitionend="checkPosition"
            >
                <div
                    v-for="(item, index) in duplicatedItems"
                    :key="index"
                    class="infinite-carousel__item"
                >
                    <slot
                        :item="item"
                        :index="index % items.length"
                    >
                        {{ item }}
                    </slot>
                </div>
            </div>
        </div>

        <button
            class="carousel-arrow carousel-arrow--right"
            aria-label="Avançar"
            @click="move(1)"
        >
            <v-icon icon="mdi-chevron-right" />
        </button>
    </div>
</template>

<script>
export default {
    props: {
        items: {
            type: Array,
            default: () => [],
        },
    },

    data() {
        return {
            position: 0,
            transitioning: false,
            paused: false,
            currentIndex: 0,
            isMoving: false,
        }
    },

    computed: {
        duplicatedItems() {
            return [
                ...this.items,
                ...this.items,
                ...this.items,
            ]
        }
    },

    mounted() {
        this.$nextTick(() => {
            this.position = this.getLoopWidth()
            this.transitioning = true
        })
    },

    methods: {
        getStep() {
            const firstItem = this.$refs.track?.querySelector(
                '.infinite-carousel__item'
            )

            if (!firstItem) return 0

            const style = getComputedStyle(this.$refs.track)
            const gap = parseFloat(style.columnGap) || 0

            return firstItem.offsetWidth + gap
        },

        getLoopWidth() {
            return this.items.length * this.getStep()
        },

        move(direction) {
            if (!this.items.length || this.isMoving) return

            const step = this.getStep()

            if (!step) return

            this.isMoving = true
            this.transitioning = true

            this.position += step * direction
        },

        checkPosition() {
            if (!this.items.length) return

            const loopWidth = this.getLoopWidth()

            if (!loopWidth) return

            // Chegou ao final da cópia central
            if (this.position >= loopWidth * 2) {
                this.resetPosition(this.position - loopWidth)
                return
            }

            // Chegou ao início da cópia central
            if (this.position < loopWidth) {
                this.resetPosition(this.position + loopWidth)
                return
            }

            this.isMoving = false
        },

        resetPosition(newPosition) {
            this.transitioning = false
            this.position = newPosition

            this.$nextTick(() => {
                // Força o navegador a aplicar a posição sem animação
                this.$refs.track?.offsetHeight

                this.transitioning = true
                this.isMoving = false
            })
        }
    },

    watch: {
        items: {
            deep: true,
            handler() {
                this.$nextTick(() => {
                    this.transitioning = false
                    this.position = this.getLoopWidth()

                    this.$nextTick(() => {
                        this.transitioning = true
                    })
                })
            }
        }
    }
}
</script>

<style scoped>
.infinite-carousel {
    position: relative;
    display: flex;
    align-items: center;
    width: 100%;
    gap: 12px;
}

.infinite-carousel__viewport {
    flex: 1;
    overflow: hidden;
    min-width: 0;
    container-type: inline-size;
    padding: 16px 10px;
    box-sizing: border-box;
}

.infinite-carousel__track {
    display: flex;
    width: max-content;
    gap: 16px;
    will-change: transform;
}

.infinite-carousel__item {
    /* Padrão: 2 cards */
    flex: 0 0 calc((100cqi - 16px) / 2);
    box-sizing: border-box;
}

/* Telas pequenas: 1 card */
@container (max-width: 600px) {
    .infinite-carousel__item {
        flex-basis: 100cqi;
    }
}

/* Telas grandes: 4 cards */
@container (min-width: 1000px) {
    .infinite-carousel__item {
        flex-basis: calc((100cqi - 48px) / 4);
    }
}

.infinite-carousel__item > * {
    width: 100%;
}

.carousel-arrow {
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    width: 40px;
    height: 40px;
    border: none;
    border-radius: 50%;
    color: rgb(var(--v-theme-on-surface));
    cursor: pointer;
    transition: background 0.2s;
}

.carousel-arrow:hover {
    background: color-mix(in srgb, #640abd, #ff80b4);
    color: white;
}
</style>
