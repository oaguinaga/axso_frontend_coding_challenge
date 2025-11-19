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
  <nav class="navigation">
    <img src="/src/assets/icons/logo.svg" alt="Company Logo" class="logo" />
    <div class="header-divider" role="presentation" aria-hidden="true"></div>
  </nav>
  <header class="header">
    <h1 class="page-title">Contract Onboarding</h1>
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
.navigation {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 24px;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);}

.logo {
  width: 60px;
  height: 60px;
  object-fit: contain;
}

.header {
  display: flex;
  align-items: center;
  gap: 24px;
  padding: 24px;
  background-color: var(--color-surface);
}

.header-divider {
  width: 1px;
  height: 1.5rem;
  background-color: var(--color-border);
  flex-shrink: 0;
}

.page-title {
  color: var(--color-text-highlight);
  font-family: "Lucida Console", Monaco, monospace;
  font-size: 36px;
  font-style: normal;
  font-weight: 300;
  line-height: 110%;
  letter-spacing: -0.36px;
  margin: 0;
}

.app-container {
  width: 100%;
  min-height: 100vh;
  padding: 24px;
}

.main-content {
  max-width: 1400px;
  margin: 0 auto;
}

/* Section Title ("Contract summary") */
.section-title {
  color: var(--color-text-primary);
  font-family: "Lucida Console", Monaco, monospace;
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
  .navigation {
    padding: 16px;
  }

  .logo {
    width: 48px;
    height: 48px;
  }

  .header {
    gap: 16px;
    padding: 16px;
  }

  .page-title {
    font-size: 28px;
  }

  .app-container {
    padding: 16px;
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
