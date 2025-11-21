<script setup>
import Accordion from './components/Accordion.vue';
import ContractDetails from './components/ContractDetails.vue';

const contractsData = [
  {
    id: 1,
    title: 'Overview',
    details: [
      { label: 'Contract Type', value: 'Existing Client - New Business too long to fit in the label' },
      { label: 'Commodity', value: 'Power' },
      { label: 'Country', value: 'France too long to fit in the label', icon: '/src/assets/icons/flag-france.svg', iconAlt: 'France flag' },
      { label: 'Signature Date', value: '26/04/2023' },
      { label: 'Period', value: '01/01/2023 - 31/12/2027' }
    ]
  },
  {
    id: 2,
    title: 'Overview',
    details: [
      { label: 'Contract Type', value: 'Existing Client - New Business' },
      { label: 'Commodity', value: 'Power' },
      { label: 'Country', value: 'France', icon: '/src/assets/icons/flag-france.svg', iconAlt: 'France flag' },
      { label: 'Signature Date', value: '26/04/2023' },
      { label: 'Period', value: '01/01/2023 - 31/12/2027' }
    ]
  }
];
</script>

<template>
  <header class="site-header">
    <div class="logo-bar">
      <img src="/src/assets/icons/logo.svg" alt="Company Logo" class="logo" />
      <div class="header-divider" role="presentation" aria-hidden="true"></div>
    </div>
    <div class="page-header">
      <h1 class="page-title">Contract Onboarding</h1>
    </div>
  </header>
  
  <div class="app-container">
    <main class="main-content">
      <h2 class="section-title">Contract Summary</h2>

      <div class="accordions-grid">
        <Accordion v-for="contract in contractsData" :key="contract.id" :title="contract.title">
          <ContractDetails :details="contract.details" />
        </Accordion>
      </div>
    </main>
  </div>
</template>

<style scoped>
.site-header {
  position: relative;
}

.logo-bar {
  z-index: 100;
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px 24px;
  box-shadow: 0 2px 8px -1px rgba(0, 0, 0, 0.1);
  background-color: var(--color-white);
}

.logo {
  width: 60px;
  height: 60px;
  object-fit: contain;
}

.page-header {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 24px;
  max-width: 1200px;
  margin: 0 auto;
}

.header-divider {
  width: 1px;
  height: 1.5rem;
  background-color: var(--color-border);
  flex-shrink: 0;
}

.page-title {
  color: var(--color-text-highlight);
  font-family: var(--font-family-mono);
  font-size: 36px;
  font-style: normal;
  font-weight: 300;
  line-height: 110%;
  letter-spacing: -0.36px;
  margin: 0;
}

.app-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
  min-height: 100vh;
}

.main-content {
  margin: 0 auto;
  padding: 24px;
  background-color: var(--color-white);
}

/* Section Title ("Contract summary") */
.section-title {
  color: var(--color-text-primary);
  font-family: var(--font-family-mono);
  font-size: 20px;
  font-style: normal;
  font-weight: 700;
  line-height: 120%;
  letter-spacing: -0.2px;
  margin: 0 0 32px 0;
}

.accordions-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
  align-items: start;
}

/* Desktop: 2 columns */
@media (min-width: 1200px) {
  .accordions-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Tablet: 2 columns if space allows, otherwise 1 */
@media (min-width: 768px) and (max-width: 1199px) {
  .accordions-grid {
    grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
  }
}

/* Mobile: 1 column */
@media (max-width: 767px) {
  .logo-bar {
    padding: 12px 16px;
  }

  .logo {
    width: 48px;
    height: 48px;
  }

  .page-header {
    gap: 16px;
    padding: 16px;
  }

  .page-title {
    font-size: 28px;
  }

  .section-title {
    font-size: 18px;
    margin-bottom: 16px;
  }

  .accordions-grid {
    gap: 16px;
  }
}
</style>
