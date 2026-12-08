<template>
  <main class="summary">
    <h1>Donation summary</h1>
    <p v-if="invalidDonationData" role="alert">
      This donation summary is missing or invalid. Return to the donation page to start again.
    </p>
    <div v-else v-for="king in kings" :key="king.name" class="king-summary">
      <h2>{{ king.name }}</h2>
      <img :src="king.photo" :alt="king.name + ' portrait'" />
      <div class="info">
        <div class="label">Total coins:</div>
        <div class="value">{{ king.coins.length }}</div>
      </div>

      <div class="info">
        <div class="label">Total value:</div>
        <div class="value">{{ king.totalValue }}</div>
      </div>
    </div>

    <button type="button" class="back-button" @click="goBack">Back to donations</button>
  </main>
</template>

<script>
import KingAPhoto from '@/static/king-1.png'
import KingBPhoto from '@/static/king-2.png'
import KingCPhoto from '@/static/king-3.png'

export default {
  data() {
    return {
      kings: [],
      invalidDonationData: false
    }
  },
  mounted() {
    this.loadDonationSummary()
  },
  methods: {
    loadDonationSummary() {
      const rawDonations = this.$route.query.donatedCoins

      if (typeof rawDonations !== 'string') {
        this.invalidDonationData = true
        return
      }

      let donations
      try {
        donations = JSON.parse(rawDonations)
      } catch {
        this.invalidDonationData = true
        return
      }

      const kingNames = ['King A', 'King B', 'King C']
      const hasExpectedKings = donations &&
        typeof donations === 'object' &&
        !Array.isArray(donations) &&
        Object.keys(donations).length === kingNames.length &&
        kingNames.every(name => Array.isArray(donations[name]))
      const seenCoinIds = new Set()
      const hasValidDonations = hasExpectedKings && kingNames.every(name =>
        donations[name].every(donation => {
          const coin = donation && donation.coin
          if (
            !coin ||
            donation.king !== name ||
            !Number.isInteger(coin.id) ||
            coin.id < 1 ||
            coin.id > 9 ||
            (coin.value !== 1 && coin.value !== 2) ||
            seenCoinIds.has(coin.id)
          ) {
            return false
          }

          seenCoinIds.add(coin.id)
          return true
        })
      )

      if (!hasValidDonations || seenCoinIds.size !== 9) {
        this.invalidDonationData = true
        return
      }

      this.kings = kingNames.map(name => ({
        name,
        coins: donations[name],
        photo: this.getKingPhoto(name),
        totalValue: donations[name].reduce((total, donation) => total + donation.coin.value, 0)
      }))
      this.kings.sort((a, b) => b.totalValue - a.totalValue || a.name.localeCompare(b.name))
    },
    goBack() {
      this.$router.push({ name: 'index' })
    },
    getKingPhoto(name) {
      switch (name) {
        case 'King A':
          return KingAPhoto
        case 'King B':
          return KingBPhoto
        case 'King C':
          return KingCPhoto
      }
    }
  }
}
</script>

<style scoped>
.summary {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  background-color: #f7f7f7;
  border-radius: 5px;
}

.summary h1 {
  font-size: 2rem;
  margin-bottom: 20px;
}

.king-summary {
  margin-bottom: 1.5rem;
}

.king-summary h2 {
  font-size: 1.5rem;
  margin-bottom: 10px;
}

.info {
  display: flex;
  flex-direction: row;
  align-items: center;
  margin-bottom: 10px;
}

.label {
  font-size: 1.2rem;
  font-weight: bold;
  margin-right: 10px;
  text-transform: uppercase;
}

.value {
  font-size: 1.2rem;
  margin-right: 10px;
}

img {
  max-width: 100px;
  max-height: 100px;
  object-fit: cover;
}

.back-button {
  background-color: #444;
  color: #fff;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 1rem;
}

.back-button:hover {
  background-color: #333;
}

.back-button:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 3px;
}
</style>
