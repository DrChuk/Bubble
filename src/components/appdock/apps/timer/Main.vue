<script setup lang="ts">
    import { ref, watch } from 'vue';
    import { useTimer } from '../../../../composables/useTimer';

    const timer = useTimer(5);
    const timerElement = ref<HTMLDivElement | null>(null);
    const ctrigger = ref<HTMLDivElement | null>(null);
    const ltrigger = ref<HTMLDivElement | null>(null);
    const rtrigger = ref<HTMLDivElement | null>(null);

    function play() {
        timerElement.value?.classList.toggle('playing', true);
        timerElement.value?.classList.toggle('paused', false);
        ctrigger.value?.classList.toggle('hidden', true);
        ltrigger.value?.classList.toggle('hidden', false);
        rtrigger.value?.classList.toggle('hidden', false);

        timer.start();
    }

    function stop() {
        timerElement.value?.classList.toggle('playing', false);
        timerElement.value?.classList.toggle('paused', false);
        ctrigger.value?.classList.toggle('hidden', false);
        ltrigger.value?.classList.toggle('hidden', true);
        rtrigger.value?.classList.toggle('hidden', true);

        timer.reset();
    }

    function pause() {
        timerElement.value?.classList.toggle('paused', true);
        ctrigger.value?.classList.toggle('hidden', true);
        ltrigger.value?.classList.toggle('hidden', false);
        rtrigger.value?.classList.toggle('hidden', false);

        timer.stop();
    }

    function onTriggerCenterClick() {
        play();
    }

    function onTriggerLeftClick() {
        timer.isPaused.value ? play() : pause();
    }

    function onTriggerRightClick() {
        stop();
    }

    watch(timer.isRunning, (newValue) => {
        if (!newValue && !timer.isPaused.value) stop();
    });
</script>

<template>
    <div class="card">
        <div class="timer" ref="timerElement">
            <div class="square" v-hover-zone="'square'">
                <div class="trigger-center" @click="onTriggerCenterClick" ref="ctrigger"></div>
                <div class="trigger-left hidden" @click="onTriggerLeftClick" ref="ltrigger"/>
                <div class="trigger-right hidden" @click="onTriggerRightClick" ref="rtrigger"/>
                <div class="timer-info">
                    <h1>{{ timer.returnString() }}</h1>
                    <p>Timer</p>
                </div>
                <div class="buttons">
                    <span class="pause" :style="`mask-image: ${timer.isPaused.value ? `url('/public/interface/play.svg')` : `url('/public/interface/pause.svg')`}`"/>
                    <span class="play" style="mask-image: url('/public/interface/play.svg')"/>
                    <span class="reset" style="mask-image: url('/public/interface/stop.svg')"/>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
    .hidden {
        display: none;
    }

    .card {
        display: flex;
        position: relative;

        justify-content: center;
        align-items: center;
        flex-direction: column;

        width: 95%;
        height: 95%;

        outline: 1px solid rgba(255, 255, 255, 0.1);
        border-radius: 15px;
        background-color: rgba(255, 255, 255, 0.05);
    }

    .card::after {
        content: "";
        position: absolute;

        top: 0;
        left: 0;
        bottom: 0;
        right: 0;

        border-radius: inherit;
        background: linear-gradient(
            45deg,
            #ffffff35 0%,
            #ffffff00 10%,
            #ffffff00 95%
        );
        padding: 1px;
        -webkit-mask: 
            linear-gradient(#fff 0 0) content-box,
            linear-gradient(#fff 0 0);
        -webkit-mask-composite: xor;
        mask-composite: exclude;
    }

    .timer {
        display: flex;
        position: relative;

        justify-content: center;
        align-items: center;
        flex-direction: column;
    }

    .trigger-center {
        position: absolute;
        cursor: pointer;

        top: 0;
        left: 0;
        width: 100%;
        height: 100%;

        z-index: 1;
    }

    .trigger-center::before {
        content: "";
        position: absolute;

        top: 0;
        left: 0;
        width: 192px;
        height: 192px;

        background: linear-gradient(0deg, #ffffff33, transparent 80%);
        transform: translateY(100%);

        pointer-events: none;
        transition: transform 0.3s ease;
    }

    .trigger-left,
    .trigger-right {
        position: absolute;
        cursor: pointer;

        top: 0;
        width: 50%;
        height: 100%;
        z-index: 2;
    }

    .trigger-left { left: 0; }
    .trigger-right { right: 0; }

    .trigger-left::before,
    .trigger-right::before {
        content: '';
        position: absolute;

        top: 0;
        left: 0;
        width: 200%;
        height: 100%;

        pointer-events: none;
        transition: transform 0.3s ease;
    }

    .trigger-left::before {
        background: linear-gradient(60deg, #ffffff33, transparent 60%);
        transform: translate(-100%, 100%);
    }

    .trigger-right::before {
        background: linear-gradient(-60deg, #ffffff33, transparent 60%);
        transform: translate(50%, 100%);
    }

    .square {
        display: flex;
        position: relative;

        justify-content: space-between;
        align-items: center;
        flex-direction: column;

        width: 192px;
        height: 192px;

        outline: 4px solid white;
        border-radius: 50px;

        overflow: hidden;
    }

    .timer:is(.playing, .paused) .trigger-left:hover::before {
        transform: translate(0%, 0%);
    }

    .timer:is(.playing, .paused) .trigger-right:hover::before {
        transform: translate(-50%, 0%);
    }

    .timer:not(.playing, .paused) .trigger-center:hover::before {
        transform: translateY(0%);
    }

    .timer-info {
        margin: auto;
        display: flex;
        position: relative;

        flex-direction: column;
        justify-content: center;
        align-items: center;
    }

    h1 {
        margin: 0;
        font-family: 'Quicksand', serif;
        font-size: 64px;
        font-weight: 900;

        color: white;
    }

    p {
        margin: 0;
        font-family: 'Quicksand', sans-serif;
        font-weight: 600;
        font-size: 18px;
        color: #BBB;
    }

    .buttons {
        display: flex;
        position: absolute;

        bottom: 8px;
        left: 50%;
        width: 100%;

        gap: 24px;
        justify-content: center;
        transform: translate(-50%, 0);
    }

    .timer:not(.playing, .paused) :is(.pause, .reset) {
        transform: translateY(100px);
    }

    .timer:is(.playing, .paused) .play {
         transform: translateY(100px)
    }

    span {
        width: 28px;
        height: 28px;

        background-color: white;
        mask-size: contain;
        mask-repeat: no-repeat;
        mask-position: center;

        transition: transform 0.4s var(--bubble-anim);
    }
</style>
