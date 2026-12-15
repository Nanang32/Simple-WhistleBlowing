<template>
  <ion-page>
    <ion-header class="maroon-header">
      <ion-toolbar>
        <div class="brand-row">
          <div class="brand-logo">
            <img
              v-if="logoTersedia"
              src="/assets/logo-univeral.png"
              alt="Logo Universitas Almarisah Madani"
              @error="logoTersedia = false"
            />
            <ion-icon v-else :icon="schoolOutline" aria-hidden="true" />
          </div>
          <div>
            <span class="brand-name">UNIVERAL</span>
            <span class="brand-subtitle">Whistleblowing System</span>
          </div>
        </div>
      </ion-toolbar>
    </ion-header>

    <ion-content class="page-content">
      <main class="page-container">
        <section class="hero">
          <div class="hero-titleline">UNIVERSITAS ALMARISAH MADANI</div>
          <h1>Berani Lapor.<br />Bersama Jaga Kampus.</h1>
          <p>Sampaikan laporan secara bertanggung jawab dan pantau proses tindak lanjutnya.</p>
          <div class="hero-image" role="img" aria-label="Ilustrasi pelaporan dan perlindungan pelapor">
            <img src="/assets/ilustrasi-whistleblowing.png" alt="Ilustrasi sistem pelaporan UNIVERAL" />
          </div>
          <div class="hero-values">
            <span><ion-icon :icon="shieldCheckmarkOutline" /> Aman</span>
            <span><ion-icon :icon="lockClosedOutline" /> Rahasia</span>
            <span><ion-icon :icon="checkmarkCircleOutline" /> Transparan</span>
          </div>
          <ion-button expand="block" class="create-button" @click="bukaFormPengaduan">
            <ion-icon slot="start" :icon="addCircleOutline" />
            Buat Laporan Baru
          </ion-button>
        </section>

        <section class="summary" aria-label="Ringkasan laporan">
          <div class="summary-card">
            <ion-icon :icon="documentsOutline" class="summary-icon" />
            <strong>{{ pengaduan.length }}</strong
            ><span>Total Laporan</span>
          </div>
          <div class="summary-card">
            <ion-icon :icon="timeOutline" class="summary-icon waiting-icon" />
            <strong>{{ hitungStatus('Menunggu') }}</strong
            ><span>Menunggu</span>
          </div>
          <div class="summary-card">
            <ion-icon :icon="checkmarkDoneCircleOutline" class="summary-icon done-icon" />
            <strong>{{ hitungStatus('Selesai') }}</strong
            ><span>Selesai</span>
          </div>
        </section>

        <section class="reports" aria-label="Daftar laporan">
          <div class="section-heading">
            <div>
              <h2>Laporan Masuk</h2>
              <p>Data dari REST API Node.js</p>
            </div>
            <ion-icon :icon="documentTextOutline" aria-hidden="true" />
          </div>

          <div class="filter-list" aria-label="Filter status laporan">
            <button
              v-for="opsi in filterOptions"
              :key="opsi"
              type="button"
              :class="['filter-chip', { selected: filterStatus === opsi }]"
              :aria-pressed="filterStatus === opsi"
              @click="filterStatus = opsi"
            >
              {{ opsi }} <span>{{ hitungStatus(opsi) }}</span>
            </button>
          </div>

          <div v-if="loading && !pengaduan.length" class="state-message">
            <ion-spinner name="crescent" />
            <p>Memuat laporan...</p>
          </div>
          <div v-else-if="error && !pengaduan.length" class="state-message" role="alert">
            <ion-icon :icon="alertCircleOutline" class="error-icon" />
            <strong>Data belum dapat ditampilkan</strong>
            <p>{{ error }}</p>
            <ion-button fill="outline" size="small" @click="ambilData">Coba lagi</ion-button>
          </div>
          <template v-else>
            <p v-if="error" class="inline-warning" role="alert">{{ error }}. Menampilkan data terakhir.</p>
            <div v-if="daftarTampil.length === 0" class="state-message">
              <ion-icon :icon="fileTrayOutline" />
              <strong>Tidak ada laporan pada filter ini</strong>
            </div>
            <div v-else class="report-list">
              <article v-for="item in daftarTampil" :key="item.id" class="report-card">
                <button
                  type="button"
                  class="report-trigger"
                  :aria-expanded="detailTerbuka === item.id"
                  @click="detailTerbuka = detailTerbuka === item.id ? null : item.id"
                >
                  <div class="report-top">
                    <span class="category-pill"><ion-icon :icon="pricetagOutline" /> {{ item.kategori }}</span>
                    <span :class="['status-pill', statusClass(item.status)]">{{ item.status }}</span>
                  </div>
                  <h3>{{ item.judul }}</h3>
                  <p class="report-desc">{{ item.isi }}</p>
                  <div class="report-bottom">
                    <span>Laporan #{{ item.id }}</span>
                    <span class="detail-label">
                      {{ detailTerbuka === item.id ? 'Tutup detail' : 'Lihat detail' }}
                      <ion-icon :icon="detailTerbuka === item.id ? chevronUpOutline : chevronForwardOutline" />
                    </span>
                  </div>
                </button>
                <div v-if="detailTerbuka === item.id" class="detail-area">
                  <p><b>Pelapor (data praktik):</b> {{ item.nama }} / {{ item.nim }}</p>
                  <p><b>Tanggapan:</b> {{ item.tanggapan || 'Belum ada tanggapan.' }}</p>
                  <p v-if="item.dibuat_pada"><b>Tanggal:</b> {{ item.dibuat_pada }}</p>
                </div>
              </article>
            </div>
          </template>
        </section>
        <p class="footer-note">UNIVERAL · Lapor • Pantau • Tindak Lanjut</p>
      </main>

      <ion-fab slot="fixed" vertical="bottom" horizontal="end" class="sync-fab">
        <ion-fab-button :disabled="loading" aria-label="Sinkronkan laporan" @click="ambilData">
          <ion-spinner v-if="loading" name="crescent" color="light" />
          <ion-icon v-else :icon="syncOutline" />
        </ion-fab-button>
      </ion-fab>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';
import { useRouter } from 'vue-router';
import { Capacitor } from '@capacitor/core';
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonContent,
  IonButton,
  IonFab,
  IonFabButton,
  IonIcon,
  IonSpinner,
  onIonViewWillEnter,
} from '@ionic/vue';
import {
  schoolOutline,
  shieldCheckmarkOutline,
  lockClosedOutline,
  checkmarkCircleOutline,
  addCircleOutline,
  documentsOutline,
  timeOutline,
  checkmarkDoneCircleOutline,
  documentTextOutline,
  alertCircleOutline,
  fileTrayOutline,
  pricetagOutline,
  chevronUpOutline,
  chevronForwardOutline,
  syncOutline,
} from 'ionicons/icons';

type Filter = 'Semua' | 'Menunggu' | 'Diproses' | 'Selesai';
interface Pengaduan {
  id: number;
  nama: string;
  nim: string;
  kategori: string;
  judul: string;
  isi: string;
  status: string;
  tanggapan?: string | null;
  dibuat_pada?: string | null;
}

const router = useRouter();
const logoTersedia = ref(true);
const pengaduan = ref<Pengaduan[]>([]);
const loading = ref(false);
const error = ref('');
const detailTerbuka = ref<number | null>(null);
const filterStatus = ref<Filter>('Semua');
const filterOptions: Filter[] = ['Semua', 'Menunggu', 'Diproses', 'Selesai'];
// const API_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000/api/pengaduan';
const API_URL =
  Capacitor.getPlatform() === 'android'
    ? 'http://10.0.2.2:3000/api/pengaduan'
    : 'http://localhost:3000/api/pengaduan';

function kunciStatus(status: string): string {
  return (status || '').trim().toLowerCase();
}
function hitungStatus(status: Filter): number {
  return status === 'Semua'
    ? pengaduan.value.length
    : pengaduan.value.filter((item) => kunciStatus(item.status) === status.toLowerCase()).length;
}
function statusClass(status: string) {
  const key = kunciStatus(status);
  return key === 'menunggu' ? 'waiting' : key === 'selesai' ? 'done' : key === 'diproses' ? 'processing' : 'other';
}
const daftarTampil = computed(() =>
  filterStatus.value === 'Semua'
    ? pengaduan.value
    : pengaduan.value.filter((item) => kunciStatus(item.status) === filterStatus.value.toLowerCase()),
);
function bukaFormPengaduan() {
  void router.push('/tambah-pengaduan');
}
async function ambilData() {
  if (loading.value) return;
  loading.value = true;
  error.value = '';
  try {
    const response = await fetch(API_URL, { headers: { Accept: 'application/json' } });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const hasil: unknown = await response.json();
    if (
      typeof hasil !== 'object' ||
      !hasil ||
      !('success' in hasil) ||
      hasil.success !== true ||
      !('data' in hasil) ||
      !Array.isArray(hasil.data)
    ) {
      throw new Error('Struktur JSON API tidak sesuai.');
    }
    pengaduan.value = hasil.data as Pengaduan[];
  } catch (err) {
    error.value = err instanceof Error ? err.message : 'Gagal mengambil data API.';
    console.error('API error:', err);
  } finally {
    loading.value = false;
  }
}
onIonViewWillEnter(() => {
  void ambilData();
});
</script>

<style scoped>
.maroon-header ion-toolbar {
  --background: #74142f;
  --color: white;
  --min-height: 72px;
  --padding-start: 14px;
  --padding-end: 14px;
}
.brand-row {
  display: flex;
  align-items: center;
  gap: 11px;
  min-height: 62px;
}
.brand-logo {
  width: 47px;
  height: 47px;
  flex: 0 0 47px;
  background: #fff;
  border: 2px solid #f0cc7a;
  border-radius: 12px;
  display: grid;
  place-items: center;
  overflow: hidden;
}
.brand-logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}
.brand-logo ion-icon {
  color: #74142f;
  font-size: 27px;
}
.brand-name {
  display: block;
  font-size: 18px;
  font-weight: 850;
  letter-spacing: 0.085em;
  line-height: 1.12;
}
.brand-subtitle {
  display: block;
  color: #ffdfad;
  font-size: 11px;
  margin-top: 3px;
}
.page-content {
  --background: #5f102a;
}
.page-container {
  max-width: 760px;
  margin: 0 auto;
  padding: 17px 15px 110px;
  background: linear-gradient(180deg, #751731 0%, #5f102a 80%);
  min-height: 100%;
}
.hero {
  border-radius: 21px;
  overflow: hidden;
  color: white;
  padding: 20px;
  background: linear-gradient(135deg, #8f1c43 0%, #5f0f2a 100%);
  box-shadow: 0 10px 25px rgba(107, 22, 49, 0.2);
}
.hero-titleline {
  display: inline-block;
  border-radius: 99px;
  color: #ffe1a9;
  font-size: 10px;
  letter-spacing: 0.1em;
  font-weight: 800;
  padding: 5px 0;
}
.hero h1 {
  font-size: 26px;
  line-height: 1.16;
  margin: 7px 0 9px;
  letter-spacing: -0.025em;
  font-weight: 850;
}
.hero p {
  line-height: 1.5;
  font-size: 12px;
  color: #ffe8ed;
  max-width: 390px;
  margin: 0 0 15px;
}
.hero-image {
  height: 163px;
  overflow: hidden;
  border-radius: 15px;
  border: 1px solid rgba(255, 255, 255, 0.45);
  background: #f0e3e7;
}
.hero-image img {
  display: block;
  height: 100%;
  width: 100%;
  object-fit: cover;
  object-position: center 65%;
}
.hero-values {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 5px;
  padding: 13px 0;
}
.hero-values span {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 11px;
  font-weight: 650;
}
.hero-values ion-icon {
  color: #ffcf72;
  font-size: 16px;
}
.create-button {
  --background: #ffd377;
  --color: #5a1429;
  --border-radius: 13px;
  --box-shadow: none;
  height: 47px;
  font-size: 13px;
  font-weight: 800;
  margin: 0;
}
.summary {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 10px;
  margin: 16px 0 22px;
}
.summary-card {
  background: #fff;
  border-radius: 15px;
  border: 1px solid #f1e2e6;
  padding: 14px 9px 12px;
  box-shadow: 0 3px 9px rgba(83, 23, 41, 0.04);
  display: flex;
  flex-direction: column;
  gap: 3px;
  align-items: flex-start;
}
.summary-icon {
  font-size: 20px;
  color: #84213f;
  margin-bottom: 3px;
}
.waiting-icon {
  color: #c78a1f;
}
.done-icon {
  color: #269871;
}
.summary-card strong {
  color: #4b1027;
  font-size: 25px;
  line-height: 1.15;
}
.summary-card span {
  color: #76666d;
  font-size: 10px;
  line-height: 1.2;
}
.section-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #ffffff;
  margin-bottom: 12px;
}
.section-heading h2 {
  font-size: 19px;
  font-weight: 850;
  margin: 0 0 2px;
}
.section-heading p {
  margin: 0;
  color: #f1c8d5;
  font-size: 11px;
}
.section-heading ion-icon {
  font-size: 25px;
  color: #ffd377;
}
.filter-list {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  padding: 2px 0 13px;
  scrollbar-width: none;
}
.filter-list::-webkit-scrollbar {
  display: none;
}
.filter-chip {
  white-space: nowrap;
  border: 1px solid #e8d3d9;
  background: white;
  padding: 9px 10px;
  border-radius: 99px;
  color: #73354b;
  font-weight: 650;
  font-size: 11px;
  display: flex;
  align-items: center;
  gap: 6px;
}
.filter-chip span {
  background: #f5e9ed;
  border-radius: 99px;
  padding: 2px 6px;
}
.filter-chip.selected {
  background: #74142f;
  border-color: #74142f;
  color: #fff;
}
.filter-chip.selected span {
  background: rgba(255, 255, 255, 0.2);
}
.report-list {
  display: grid;
  gap: 12px;
}
.report-card {
  border-radius: 15px;
  background: white;
  overflow: hidden;
  border: 1px solid #eedce2;
  box-shadow: 0 4px 12px rgba(88, 18, 48, 0.045);
  border-left: 4px solid #a02a50;
}
.report-trigger {
  display: block;
  width: 100%;
  border: 0;
  background: transparent;
  padding: 16px;
  text-align: left;
  color: inherit;
  cursor: pointer;
}
.report-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 5px;
  flex-wrap: wrap;
}
.category-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  background: #fbedf1;
  color: #882a4b;
  padding: 5px 8px;
  border-radius: 99px;
  font-size: 10px;
  font-weight: 700;
}
.status-pill {
  border-radius: 99px;
  padding: 6px 9px;
  font-size: 10px;
  font-weight: 750;
}
.status-pill.waiting {
  background: #fff2cf;
  color: #985d06;
}
.status-pill.processing {
  background: #e6efff;
  color: #2455a0;
}
.status-pill.done {
  background: #e0f7e9;
  color: #197846;
}
.status-pill.other {
  background: #f0edf1;
  color: #555;
}
.report-card h3 {
  font-size: 16px;
  line-height: 1.3;
  margin: 12px 0 5px;
  font-weight: 800;
  color: #411525;
}
.report-desc {
  font-size: 12px;
  line-height: 1.55;
  color: #78666d;
  margin: 0;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 2;
  overflow: hidden;
}
.report-bottom {
  margin-top: 15px;
  padding-top: 11px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-top: 1px solid #f2e5e9;
  color: #95858b;
  font-size: 11px;
}
.detail-label {
  color: #7e2141;
  font-weight: 800;
  display: inline-flex;
  gap: 3px;
  align-items: center;
}
.detail-area {
  background: #fff9fa;
  border-top: 1px solid #f1e3e6;
  padding: 7px 16px 13px;
  font-size: 11px;
  line-height: 1.6;
  color: #5d4650;
}
.detail-area p {
  margin: 5px 0;
  overflow-wrap: anywhere;
}
.state-message {
  min-height: 130px;
  background: white;
  border: 1px solid #ecdfe2;
  border-radius: 16px;
  padding: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: #6c5260;
  text-align: center;
}
.state-message ion-icon {
  font-size: 28px;
  color: #8a2548;
}
.state-message p {
  margin: 0;
  font-size: 12px;
}
.state-message ion-button {
  --color: #74142f;
  --border-color: #74142f;
}
.state-message .error-icon {
  color: #c53535;
}
.inline-warning {
  color: #b32b4c;
  font-size: 12px;
}
.sync-fab {
  margin-right: 8px;
  margin-bottom: 12px;
}
.sync-fab ion-fab-button {
  --background: #74142f;
  --background-activated: #5f0f2a;
  --box-shadow: 0 6px 20px rgba(89, 16, 43, 0.3);
}
.footer-note {
  margin: 26px 0 0;
  text-align: center;
  color: #eac0cd;
  font-size: 10px;
}
@media (min-width: 600px) {
  .hero {
    padding: 24px 26px;
  }
  .hero-image {
    height: 220px;
  }
  .hero h1 {
    font-size: 31px;
  }
}
</style>
