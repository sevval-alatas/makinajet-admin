<template>
  <div class="privacy-page">
    <header class="privacy-header">
      <router-link to="/login" class="privacy-brand" aria-label="Yönetici girişine dön">
        <MakinaJetLogo />
      </router-link>
      <router-link to="/login" class="back-link">
        <q-icon name="arrow_back" size="18px" />
        Yönetici girişine dön
      </router-link>
    </header>

    <main class="privacy-content">
      <div class="privacy-eyebrow">
        <q-icon name="verified_user" size="16px" />
        KİŞİSEL VERİLERİN KORUNMASI
      </div>
      <h1>Gizlilik Politikası</h1>
      <p class="privacy-updated">Son güncelleme: 23 Kasım 2026</p>
      <p class="privacy-intro">
        Makinem Burada olarak kişisel verilerinizin gizliliğine ve güvenliğine önem veriyoruz.
        Bu politika, Makinem Burada hizmetlerini kullanırken işlenebilecek kişisel veriler ve
        bu verilerin kullanımına ilişkin temel bilgileri açıklar.
      </p>

      <div class="privacy-notice">
        <q-icon name="info" size="20px" />
        <p>
          Kişisel verileriniz, hizmetin sunulması ve yasal yükümlülüklerin yerine
          getirilmesi için gerekli olduğu ölçüde işlenir.
        </p>
      </div>

      <section>
        <h2>1. İşlenebilecek kişisel veriler</h2>
        <p>
          Makinem Burada’i kullanımınıza bağlı olarak aşağıdaki veri türleri işlenebilir:
        </p>
        <ul>
          <li>Hesap oluşturma ve iletişim bilgileri (ad, telefon numarası ve e-posta adresi gibi).</li>
          <li>İlan, mağaza ve profil bilgileriniz ile yüklediğiniz fotoğraf ve içerikler.</li>
          <li>İlan, kredi ve ödeme işlemlerine ilişkin kayıtlar.</li>
          <li>Hizmetin güvenli ve düzgün çalışması için gerekli işlem, cihaz ve erişim kayıtları.</li>
          <li>Destek taleplerinizde veya bizimle iletişiminizde paylaştığınız bilgiler.</li>
        </ul>
      </section>

      <section>
        <h2>2. İşleme amaçları</h2>
        <p>Kişisel verileriniz; hesabınızı oluşturup yönetmek, ilan ve mağaza hizmetlerini sunmak, işlemlerinizi gerçekleştirmek, taleplerinize yanıt vermek, hizmet güvenliğini sağlamak ve yasal yükümlülükleri yerine getirmek amaçlarıyla işlenebilir.</p>
      </section>

      <section>
        <h2>3. Hukuki sebepler</h2>
        <p>
          Verileriniz, 6698 sayılı Kişisel Verilerin Korunması Kanunu’nun 5. maddesinde
          belirtilen; sözleşmenin kurulması veya ifası, hukuki yükümlülüklerin yerine
          getirilmesi, bir hakkın tesisi veya korunması, meşru menfaat ve gerektiğinde
          açık rıza hukuki sebeplerine dayanılarak işlenebilir.
        </p>
      </section>

      <section>
        <h2>4. Verilerin paylaşılması</h2>
        <p>
          Kişisel verileriniz, hizmetin sunulması için gerekli olduğu ölçüde hizmet
          sağlayıcılarla, yetkili kamu kurum ve kuruluşlarıyla veya hukuken yetkili
          kişilerle paylaşılabilir. İlanlarda yayımlamayı tercih ettiğiniz bilgiler,
          Makinem Burada kullanıcıları tarafından görüntülenebilir.
        </p>
      </section>

      <section>
        <h2>5. Saklama ve güvenlik</h2>
        <p>
          Verileriniz, işleme amaçları için gerekli süre boyunca ve ilgili mevzuatta
          öngörülen saklama sürelerine uygun olarak tutulur; süre sonunda silinir,
          yok edilir veya anonim hâle getirilir. Verilerinizi yetkisiz erişim,
          değiştirme veya kayba karşı korumak için uygun teknik ve idari tedbirler
          uygulanır.
        </p>
      </section>

      <section>
        <h2>6. Haklarınız</h2>
        <p>
          KVKK’nın 11. maddesi kapsamındaki haklarınız arasında kişisel verilerinizin
          işlenip işlenmediğini öğrenme, bilgi talep etme, verilerin düzeltilmesini
          veya silinmesini isteme ve kanunda belirtilen diğer hakları kullanma
          bulunur. Taleplerinizi Makinem Burada üzerinden kullandığınız iletişim kanallarını
          kullanarak iletebilirsiniz.
        </p>
      </section>

      <section>
        <h2>7. Hesap silme talebi</h2>
        <p>
          Makinem Burada hesabınızın silinmesini talep etmek için
          <a href="mailto:marketim.info@gmail.com">marketim.info@gmail.com</a>
          adresine e-posta gönderin. Talebinizi işleme alabilmemiz için hesabınızla
          eşleşen bilgileri e-postanızda belirtin.
        </p>
      </section>

      <section>
        <h2>8. Politikadaki değişiklikler</h2>
        <p>
          Hizmetlerimiz veya ilgili mevzuat değiştiğinde bu politika güncellenebilir.
          Güncel metin bu sayfada yayımlanır.
        </p>
      </section>
    </main>

    <footer class="privacy-footer">
      <span>© {{ new Date().getFullYear() }} Makinem Burada</span>
      <router-link to="/login">Yönetici girişi</router-link>
    </footer>
  </div>
</template>

<script setup>
import { onBeforeUnmount, onMounted } from 'vue'
import MakinaJetLogo from '@/components/MakinaJetLogo.vue'

let previousTitle = ''

onMounted(() => {
  previousTitle = document.title
  document.title = 'Gizlilik Politikası — Makinem Burada'
})

onBeforeUnmount(() => {
  document.title = previousTitle
})
</script>

<style scoped lang="scss">
.privacy-page {
  min-height: 100vh;
  background: #f8fafc;
}

.privacy-header {
  min-height: 82px;
  padding: 14px max(24px, calc((100% - 1040px) / 2));
  background: #0d1622;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.privacy-brand {
  text-decoration: none;
}

.back-link {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  color: #cbd5e1;
  font-size: 13px;
  font-weight: 600;
  text-decoration: none;

  &:hover {
    color: #ffffff;
  }
}

.privacy-content {
  width: min(100% - 40px, 800px);
  margin: 56px auto 72px;
  padding: 44px 52px;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  box-shadow: 0 8px 30px rgba(15, 23, 42, 0.04);

  h1 {
    margin: 12px 0 5px;
    color: #0f172a;
    font-size: clamp(30px, 5vw, 40px);
    letter-spacing: -1.2px;
  }

  h2 {
    margin: 0 0 10px;
    color: #172033;
    font-size: 17px;
    letter-spacing: -0.2px;
  }

  p,
  li {
    color: #475569;
    font-size: 14px;
    line-height: 1.8;
  }

  section {
    margin-top: 30px;
  }

  ul {
    margin: 12px 0 0;
    padding-left: 22px;
  }

  li {
    padding-left: 4px;
    margin: 5px 0;
  }

  a {
    color: #ea580c;
    font-weight: 600;
    text-decoration: none;

    &:hover {
      text-decoration: underline;
    }
  }
}

.privacy-eyebrow {
  display: flex;
  align-items: center;
  gap: 7px;
  color: #ea6412;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.8px;
}

.privacy-updated {
  margin: 0 0 22px;
  color: #64748b !important;
  font-size: 12px !important;
}

.privacy-intro {
  margin: 0;
  font-size: 15px !important;
}

.privacy-notice {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  margin-top: 26px;
  padding: 15px 17px;
  color: #ea6412;
  background: #fff7ed;
  border: 1px solid #fed7aa;
  border-radius: 10px;

  p {
    margin: 0;
    color: #7c2d12;
    font-size: 13px;
    line-height: 1.65;
  }
}

.privacy-footer {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  width: min(100% - 40px, 800px);
  margin: 0 auto;
  padding: 0 0 28px;
  color: #64748b;
  font-size: 12px;

  a {
    color: #ea6412;
    font-weight: 600;
    text-decoration: none;
  }
}

@media (max-width: 600px) {
  .privacy-header {
    min-height: 70px;
    padding: 10px 16px;
  }

  .privacy-header :deep(.mj-logo-tagline) {
    display: none;
  }

  .back-link {
    font-size: 11px;
  }

  .privacy-content {
    width: calc(100% - 24px);
    margin: 20px auto 36px;
    padding: 28px 22px;
  }

  .privacy-footer {
    width: calc(100% - 32px);
  }
}
</style>
