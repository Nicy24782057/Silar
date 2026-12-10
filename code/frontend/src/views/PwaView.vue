<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import AppIcon from '../components/AppIcon.vue';
import AppDialog from '../components/AppDialog.vue';
import { online } from '../network';
const prompt=ref(null);const message=ref('');const update=ref(null);
const guide=ref(false);
const capture=event=>{event.preventDefault();prompt.value=event;};
onMounted(async()=>{window.addEventListener('beforeinstallprompt',capture);if('serviceWorker'in navigator){const registration=await navigator.serviceWorker.getRegistration();update.value=registration?.waiting||null;}});
onUnmounted(()=>window.removeEventListener('beforeinstallprompt',capture));
async function install(){if(!prompt.value)return;await prompt.value.prompt();const result=await prompt.value.userChoice;message.value=result.outcome==='accepted'?'Permintaan pemasangan diterima.':'Pemasangan dibatalkan; kamu tetap dapat memakai browser.';prompt.value=null;}
function activate(){update.value?.postMessage('ACTIVATE_UPDATE');navigator.serviceWorker.addEventListener('controllerchange',()=>location.reload(),{once:true});}
</script>
<template>
 <div class="page-heading"><div><div class="eyebrow">AKSES APLIKASI</div><h1>Aplikasi & Koneksi</h1><p class="subtitle">Akses SILAR dari browser atau pasang sebagai aplikasi.</p></div><span class="page-private"><AppIcon name="shield" :size="15" />Sesuai kewenangan</span></div>
 <div class="shared-info-banner connection-banner" :class="{offline:!online}" role="status"><AppIcon :name="online?'globe':'alert'" :size="23" /><div><strong>{{ online?'Jaringan perangkat tersedia':'Perangkat sedang offline' }}</strong><p>Status layanan diperiksa saat Anda membuka data.</p></div><span class="badge">{{ online?'Online':'Offline' }}</span></div>
 <div class="info-grid connection-cards">
  <section class="card pwa-card">
   <header class="brand-banner">
    <span class="heading-icon"><AppIcon name="device" :size="25" /></span>
    <h2>Pasang SILAR</h2>
    <p>Buka SILAR langsung dari ikon aplikasi di perangkat Anda.</p>
   </header>
   <div class="pwa-body">
    <h3>Pasang dari browser</h3>
    <p>Buka SILAR di tab browser saat online. Gunakan tombol Pasang aplikasi jika tersedia, atau ikuti panduan untuk menemukan menu pemasangan di browser Anda.</p>
    <div class="pwa-actions">
     <button v-if="prompt" class="primary" @click="install">Pasang aplikasi</button>
     <button :class="prompt ? 'secondary' : 'primary'" @click="guide=true">
      <AppIcon name="device" :size="18" />Panduan pemasangan
     </button>
    </div>
    <p v-if="message" class="pwa-install-status" role="status">{{ message }}</p>
    <button v-if="update" class="pwa-update" @click="activate">Gunakan pembaruan aplikasi</button>
   </div>
  </section>
  <section class="card pwa-card">
   <header class="brand-banner">
    <span class="heading-icon"><AppIcon name="lock" :size="25" /></span>
    <h2>Ketika offline</h2>
    <p>Sebagian tampilan yang pernah dimuat dapat dibuka kembali.</p>
   </header>
   <div class="pwa-body">
    <h3>Tetap membutuhkan koneksi</h3>
    <p>Masuk akun, laporan, draft, bukti, media privat, dan hasil analisis.</p>
    <hr>
    <p>Draft tidak disimpan atau disinkronkan secara offline.</p>
    <p class="fine">Hubungkan perangkat sebelum melanjutkan tindakan.</p>
   </div>
  </section>
 </div>
 <aside class="shared-info-banner"><AppIcon name="shield" :size="22" /><div><strong>Data privat tetap terlindungi</strong><p>Token dan data privat tidak dimasukkan ke cache aplikasi. Pemasangan aplikasi tidak memperluas kewenangan akun.</p></div></aside>
 <AppDialog v-if="guide" title="Panduan pemasangan" @close="guide=false">
  <div class="pwa-install-guide">
   <p>Buka SILAR di tab browser saat online, lalu pilih panduan sesuai perangkat dan browser Anda.</p>

   <details name="install-platform">
    <summary>Komputer · Google Chrome</summary>
    <ol>
     <li>Klik ikon <strong>Instal</strong> di ujung kanan kolom alamat jika tersedia.</li>
     <li>Jika ikon tidak muncul, buka <strong>⋮</strong> → <strong>Transmisikan, simpan, dan bagikan</strong> → <strong>Instal halaman sebagai aplikasi</strong>.</li>
     <li>Konfirmasi pemasangan. Ikon SILAR juga bisa ditemukan di <code>chrome://apps</code>.</li>
    </ol>
   </details>

   <details name="install-platform">
    <summary>Komputer · Microsoft Edge</summary>
    <ol>
     <li>Klik ikon pemasangan di ujung kanan kolom alamat jika tersedia.</li>
     <li>Jika ikon tidak muncul, buka <strong>⋯</strong> → <strong>Alat lainnya</strong> → <strong>Aplikasi</strong> → <strong>Instal situs ini sebagai aplikasi</strong>.</li>
     <li>Klik <strong>Instal</strong>. Ikon SILAR juga bisa ditemukan di <code>edge://apps</code>.</li>
    </ol>
   </details>

   <details name="install-platform">
    <summary>Android · Google Chrome</summary>
    <ol>
     <li>Ketuk <strong>⋮</strong> di sebelah kanan kolom alamat.</li>
     <li>Pilih <strong>Instal dan buat pintasan</strong> atau <strong>Tambahkan ke layar utama</strong>, sesuai menu yang muncul.</li>
     <li>Pilih <strong>Instal</strong> jika Chrome menampilkan pilihan pemasangan, lalu ikuti konfirmasi di layar.</li>
    </ol>
   </details>

   <details name="install-platform">
    <summary>iPhone dan iPad · Safari</summary>
    <ol>
     <li>Ketuk <strong>Bagikan</strong>. Jika tombolnya tidak terlihat, cari di menu <strong>Lainnya</strong> Safari.</li>
     <li>Pilih <strong>Tambah ke Layar Utama</strong>. Jika belum terlihat, perluas daftar tindakan di menu Bagikan.</li>
     <li>Aktifkan <strong>Buka sebagai App Web</strong> jika tersedia, lalu ketuk <strong>Tambah</strong>.</li>
    </ol>
   </details>

   <details name="install-platform">
    <summary>Mac · Safari (macOS Sonoma 14 atau lebih baru)</summary>
    <ol>
     <li>Buka menu <strong>File</strong> atau klik <strong>Bagikan</strong>, lalu pilih <strong>Tambah ke Dock</strong>.</li>
     <li>Konfirmasi nama SILAR, lalu klik <strong>Tambah</strong>.</li>
    </ol>
   </details>

   <p><strong>Setelah terpasang,</strong> buka ikon SILAR dari daftar aplikasi, layar utama, atau Dock.</p>
   <p>Jika pilihan pemasangan belum terlihat, buka SILAR langsung di browser yang sesuai dan muat ulang saat online. Anda tetap bisa memakai SILAR dari tab browser.</p>
  </div>
  <template #actions><button @click="guide=false">Tutup</button></template>
 </AppDialog>
</template>

<style scoped>
@supports (grid-template-rows: subgrid) {
 @media (width > 1000px) {
  .connection-cards {
   grid-template-rows: auto 1fr;
   row-gap: 0;
  }

  .connection-cards > .pwa-card {
   display: grid;
   grid-row: span 2;
   grid-template-rows: subgrid;
  }
 }
}

.pwa-actions {
 display: flex;
 flex-wrap: wrap;
 gap: 8px;
}

.pwa-install-status,
.pwa-update {
 margin-top: 12px;
}

.pwa-install-guide > p:last-child {
 margin-bottom: 0;
 color: var(--muted);
}

.pwa-install-guide details {
 border: 1px solid var(--line);
 border-radius: 8px;
 background: var(--panel);
 padding: 0;
 margin: 0 0 8px;
}

.pwa-install-guide details:last-of-type {
 margin-bottom: 16px;
}

.pwa-install-guide summary {
 padding: 10px 14px;
}

.pwa-install-guide ol {
 margin: 0;
 padding: 0 16px 12px 32px;
}

.pwa-install-guide li + li {
 margin-top: 5px;
}
</style>
