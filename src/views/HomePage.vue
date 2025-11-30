<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-title>myCuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar color="primary">
          <ion-title size="large">myCuaca Jakarta</ion-title>
        </ion-toolbar>
      </ion-header>

    <div v-if="loading" class="ion-text-center ion-padding" style="margin-top: 20px;">
      <ion-spinner name="cresent"></ion-spinner>
      <p>Mengambil data cuaca...</p>
    </div>

      <ion-list v-else>
        <ion-list-header>
          <ion-label>
            <h1>Prakiraan Cuaca</h1>
            <p>Lokasi: Lat -6.2, Long 106.8</p>
          </ion-label>
        </ion-list-header>

        <ion-item v-for="(item, index) in weatherList" :key="index">
          <ion-label>
            <h2>{{ formatTime(item.time) }}</h2>
            <p>Waktu Pengukuran</p>
          </ion-label>

          <ion-note slot="end" :class="getTempClass(item.temp)">
            {{ item.temp }} C
          </ion-note>
        </ion-item>
      </ion-list>
      
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonSpinner, IonList, IonListHeader, IonItem, IonLabel, IonNote } from '@ionic/vue';
import { ref, onMounted } from 'vue';

cons weatherList = ref<any[]>([]);
cons loading = ref(true);

const fetchData = async () => {
  try {
    const response = await fetch('https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m');
    const data = await response.json();

    conts times= data.hourly.time;
    conts temps = data.hourly.temperature_2m;

    const combinedData = times.slice(0,24).map((time:string, index: number) => {
      return {
        time: time,
        temp: temps[index]
      };
    });

    weatherList.value = combinedData;
  } catch (error) {
    console.error("Gagal mengambil data:", error);
    alert("Gagal memuat data cuaca");
  } finnaly {
    loading.value = false;
  }
};

const formatTime = (isoString: string) => {
  conts date = new Date(isoString);
  return date.toLocaleString('id-ID', {
    day: 'numeric'
    month: 'short'
    hour: '2-digit'
    minute: '2-digit'
  });
};

conts getTempClass = (temp: number) => {
  return temp > 30 ? 'temp-high' : 'temp-normal';
};

onMounted(() => {
  fetchData();
});

</script>

<style scoped>
  .temp-high {
    color: red;
    font-weight: bold;
  }

  .temp-normal {
    color: blue;
  }

  ion-note{
    font-size: 0.9em;
  }
</style>
