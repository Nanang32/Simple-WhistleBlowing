
<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-buttons slot="start">
          <ion-back-button default-href="/home" />
        </ion-buttons>
        <ion-title>Tambah Pengaduan</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">
      <h2>Form Pengaduan Mahasiswa</h2>
      <p>Silakan isi data pengaduan.</p>

      <form @submit.prevent="kirimPengaduan">
        <ion-list>
          <ion-item>
            <ion-input
              v-model="form.nama"
              label="Nama Mahasiswa"
              label-placement="stacked"
              placeholder="Masukkan nama"
              required
            />
          </ion-item>

          <ion-item>
            <ion-input
              v-model="form.nim"
              label="NIM"
              label-placement="stacked"
              placeholder="Masukkan NIM"
              required
            />
          </ion-item>

          <ion-item>
            <ion-select
              v-model="form.kategori"
              label="Kategori"
              label-placement="stacked"
            >
              <ion-select-option value="Fasilitas">
                Fasilitas
              </ion-select-option>
              <ion-select-option value="Akademik">
                Akademik
              </ion-select-option>
              <ion-select-option value="Etika">
                Etika
              </ion-select-option>
              <ion-select-option value="Layanan">
                Layanan
              </ion-select-option>
            </ion-select>
          </ion-item>

          <ion-item>
            <ion-input
              v-model="form.judul"
              label="Judul Pengaduan"
              label-placement="stacked"
              placeholder="Masukkan judul"
              required
            />
          </ion-item>

          <ion-item>
            <ion-textarea
              v-model="form.isi"
              label="Isi Pengaduan"
              label-placement="stacked"
              placeholder="Jelaskan permasalahan"
              :auto-grow="true"
              :rows="4"
              required
            />
          </ion-item>
        </ion-list>

        <ion-text v-if="error" color="danger">
          <p>{{ error }}</p>
        </ion-text>

        <ion-button
          expand="block"
          type="submit"
          class="ion-margin-top"
          :disabled="loading"
        >
          {{ loading ? 'Menyimpan...' : 'Kirim Pengaduan' }}
        </ion-button>
      </form>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { reactive, ref } from 'vue';
import { useRouter } from 'vue-router';
import { Capacitor } from '@capacitor/core';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonButtons,
  IonBackButton,
  IonContent,
  IonList,
  IonItem,
  IonInput,
  IonSelect,
  IonSelectOption,
  IonTextarea,
  IonButton,
  IonText
} from '@ionic/vue';

const router = useRouter();
const loading = ref(false);
const error = ref('');

const form = reactive({
  nama: '',
  nim: '',
  kategori: 'Fasilitas',
  judul: '',
  isi: ''
});

// const API_URL =
//   import.meta.env.VITE_API_URL ||
//   'http://localhost:3000/api/pengaduan';

const API_URL =
  Capacitor.getPlatform() === 'android'
    ? 'http://10.0.2.2:3000/api/pengaduan'
    : 'http://localhost:3000/api/pengaduan';

async function kirimPengaduan() {
  error.value = '';

  if (
    !form.nama.trim() ||
    !form.nim.trim() ||
    !form.judul.trim() ||
    !form.isi.trim()
  ) {
    error.value = 'Lengkapi seluruh data.';
    return;
  }

  loading.value = true;

  try {
    const response = await fetch(API_URL, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        nama: form.nama.trim(),
        nim: form.nim.trim(),
        kategori: form.kategori,
        judul: form.judul.trim(),
        isi: form.isi.trim()
      })
    });

    const hasil = await response.json();

    if (!response.ok || !hasil.success) {
      throw new Error(
        hasil.message || 'Gagal menyimpan pengaduan'
      );
    }

    alert('Pengaduan berhasil dikirim!');
    router.push('/home');

  } catch (err) {
    error.value = err instanceof Error
      ? err.message
      : 'Gagal menghubungi API.';
  } finally {
    loading.value = false;
  }
}
</script>
