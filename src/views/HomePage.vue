<template>
  <ion-page>
    <HeaderComponent :title="'Meus Gastos'" />

    <ion-content>
      <ion-card class="fixed card-cinza">
        <ion-card-header>
          <ion-card-title>Cadastrar</ion-card-title>
          <ion-card-subtitle>Novos gastos</ion-card-subtitle>
        </ion-card-header>

        <ion-card-content>
          <ion-item>
            <ion-input v-model="gasto.descricao" placeholder="Descrição"></ion-input>
          </ion-item>
          <ion-item>
            <ion-input v-model="gasto.valor" placeholder="Valor"></ion-input>
          </ion-item>
          <ion-item>
            <ion-input v-model="gasto.data" placeholder="Data"></ion-input>
          </ion-item>
          <ion-button @click="adicionarGasto" class="ion-float-right ion-margin-top ion-margin-bottom"
            color="success"> <ion-icon :icon="addOutline"></ion-icon></ion-button>
        </ion-card-content>
      </ion-card>

      <ion-list>
        <ion-item v-for="(item, index) in gastos" :key="index">
          <ion-label>
            <strong class="descricao">{{ item.descricao }}</strong><br>
            Valor: R$ {{ item.valor }}<br>
            Data: {{ item.data }}
          </ion-label>
          <ion-button color="danger" slot="end" @click="excluirGasto(index)">
            <ion-icon :icon="closeOutline"></ion-icon>
          </ion-button>
          <ion-button color="primary" slot="end" @click="editarGasto(index)">
            <ion-icon :icon="createOutline"></ion-icon>
          </ion-button>
        </ion-item>
      </ion-list>

      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Blank</ion-title>
        </ion-toolbar> <ion-button color="primary" slot="end" @click="editarGasto(index)">
          <ion-icon :icon="createOutline"></ion-icon>
        </ion-button>
      </ion-header>


    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">

import HeaderComponent from '@/components/HeaderComponent.vue';
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonCard, IonCardHeader, IonCardTitle, IonCardSubtitle, IonCardContent, IonList, IonItem, IonLabel, IonInput, IonButton } from '@ionic/vue';
import { reactive, ref } from 'vue';
import type { gasto as GastoModel } from '@/models/gasto';
import { createOutline, closeOutline, addOutline } from 'ionicons/icons';

const gasto = reactive({
  descricao: '',
  valor: '',
  data: ''
});

const gastos = reactive<GastoModel[]>([
  { descricao: "Cinema", valor: 50, data: "03/09/2025" },
  { descricao: "Supermercado", valor: 150.75, data: "15/09/2025" },
  { descricao: "Transporte", valor: 50.00, data: "12/09/2025" },
  { descricao: "Lazer", valor: 200.00, data: "13/09/2025" },
  { descricao: "Mensalidade Unifacisa", valor: 900.00, data: "30/09/2025" }
])

function adicionarGasto() {
  if (gasto.descricao && gasto.valor && gasto.data) {
    gastos.push({ ...gasto, valor: Number(gasto.valor) });
    gasto.descricao = '';
    gasto.valor = '';
    gasto.data = '';
  }
}

function excluirGasto(index: number) {
  gastos.splice(index, 1);
}

function editarGasto(index: number) {
  const item = gastos[index];
  gasto.descricao = item.descricao;
  gasto.valor = item.valor.toString();
  gasto.data = item.data;
  gastos.splice(index, 1);
}
</script>

<style scoped>
#container {
  text-align: center;

  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;

  color: #8c8c8c;

  margin: 0;
}

#container a {
  text-decoration: none;
}

.descricao {
  font-size: 1.3em;
}

.card-cinza {
  background-color: #f1f1f1;
}
</style>