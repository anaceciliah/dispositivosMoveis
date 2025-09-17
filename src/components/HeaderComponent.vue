<template>
    <ion-header :translucent="true">
        <ion-toolbar>
            <ion-buttons slot="start">
                <ion-back-button default-href="/"></ion-back-button>
            </ion-buttons>

            <ion-title>{{ props.title }}</ion-title>
        </ion-toolbar>
    </ion-header>
</template>

<script setup lang="ts">
import { IonHeader, IonTitle, IonToolbar } from '@ionic/vue';
import { defineProps } from 'vue';  
import { IonButtons, IonBackButton } from '@ionic/vue';

const props = defineProps(['title']);

</script>