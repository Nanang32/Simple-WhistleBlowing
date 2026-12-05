
<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Pengaduan Mahasiswa</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <!-- TOMBOL TAMBAH PENGADUAN -->
      <ion-button
        expand="block"
        color="primary"
        @click="bukaFormPengaduan"
      >
        <ion-icon
          slot="start"
          :icon="addOutline"
        ></ion-icon>
        Tambah Pengaduan
      </ion-button>

      <!-- TOMBOL SYNC -->
      <ion-fab
        slot="fixed"
        vertical="bottom"
        horizontal="end"
      >
        <ion-fab-button
          color="primary"
          :disabled="loading"
          @click="ambilData"
          aria-label="Sinkronkan data pengaduan"
        >
          <ion-icon :icon="syncOutline"></ion-icon>
        </ion-fab-button>
      </ion-fab>

      <!-- LOADING -->
      <div v-if="loading">
        Memuat data pengaduan...
      </div>

      <!-- ERROR -->
      <ion-text v-else-if="error" color="danger">
        <p>{{ error }}</p>
      </ion-text>

      <!-- DAFTAR PENGADUAN -->
      <ion-list v-else-if="pengaduan.length > 0">
        <ion-item
          v-for="item in pengaduan"
          :key="item.id"
        >
          <ion-label>
            <h2>{{ item.judul }}</h2>
            <p>Nama: {{ item.nama }}</p>
            <p>NIM: {{ item.nim }}</p>
            <p>Kategori: {{ item.kategori }}</p>
            <p>Pengaduan: {{ item.isi }}</p>
            <p>Status: {{ item.status }}</p>
          </ion-label>
        </ion-item>
      </ion-list>

      <!-- DATA KOSONG -->
      <p v-else>Belum ada pengaduan.</p>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { useRouter } from 'vue-router';

import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonButton,
  IonFab,
  IonFabButton,
  IonIcon,
  IonList,
  IonItem,
  IonLabel,
  IonText,
  onIonViewWillEnter
} from '@ionic/vue';

import {
  syncOutline,
  addOutline
} from 'ionicons/icons';

// ROUTER
const router = useRouter();

// TIPE DATA
interface Pengaduan {
  id: number;
  nama: string;
  nim: string;
  kategori: string;
  judul: string;
  isi: string;
  status: string;
}

// STATE
const pengaduan = ref<Pengaduan[]>([]);
const loading = ref(false);
const error = ref('');

// ALAMAT REST API
const API_URL =
  import.meta.env.VITE_API_URL ||
  'http://localhost:3000/api/pengaduan';

// NAVIGASI KE FORM PENGADUAN
function bukaFormPengaduan() {
  router.push('/tambah-pengaduan');
}

// MENGAMBIL DATA DARI API
async function ambilData() {
  loading.value = true;
  error.value = '';

  try {
    const response = await fetch(API_URL);

    if (!response.ok) {
      throw new Error('HTTP ' + response.status);
    }

    const hasil = await response.json();

    if (
      !hasil.success ||
      !Array.isArray(hasil.data)
    ) {
      throw new Error('Format JSON tidak sesuai');
    }

    pengaduan.value = hasil.data;

  } catch (err) {
    error.value = 'Gagal mengambil data dari API.';
    console.error('ERROR API:', err);

  } finally {
    loading.value = false;
  }
}

// MUAT DATA SAAT HALAMAN DIBUKA
onIonViewWillEnter(() => {
  ambilData();
});
</script>