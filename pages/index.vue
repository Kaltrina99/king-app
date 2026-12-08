<template>
  <main class="page">
    <h1>Distribute coins among the kings</h1>
    <div
      v-for="king in kings"
      :key="king.name"
      class="page-king"
    >
      <h2 class="page-king-heading">
        <button
          type="button"
          @click="selectKing(king)"
          :aria-pressed="king === selectedKing"
          :class="{ selected: king === selectedKing }"
          class="page-king-name"
        >
          <img
            :src="king.photo"
            :class="king === selectedKing ? 'page-selected-photo' : 'page-king-photo'"
            alt=""
          />
          <span>{{ king.name }}</span>
        </button>
      </h2>
      <div class="page-coins-container" role="group" :aria-label="'Available coins for ' + king.name">
        <button
          type="button"
          v-for="coin in availableCoins"
          :key="coin.id"
          @click="donateCoin(king, coin)"
          :class="{ silver: coin.value === 1, golden: coin.value === 2 }"
          class="page-coin"
          :disabled="selectedKing === null"
          :aria-label="'Donate ' + coin.value + ' ' + (coin.value === 1 ? 'coin' : 'coins') + ' to ' + king.name"
        >
          {{ coin.value }} {{ coin.value === 1 ? 'coin' : 'coins' }}
        </button>
      </div>
      <div class="page-coins-container" role="group" :aria-label="'Donated coins for ' + king.name">
        <button
          type="button"
          v-for="coin in donatedCoins[king.name]"
          :key="coin.coin.id"
          @click="revokeDonation(king, coin)"
          :class="{ silver_rev: coin.coin.value === 1, golden_rev: coin.coin.value === 2 }"
          class="page-donated-coin"
          :aria-label="'Remove ' + coin.coin.value + ' ' + (coin.coin.value === 1 ? 'coin' : 'coins') + ' from ' + king.name"
        >
          {{ coin.coin.value }} {{ coin.coin.value === 1 ? 'coin' : 'coins' }}
        </button>
      </div>
    </div>
    <button
      type="button"
      @click="submitDonation"
      :disabled="!canSubmit"
      class="page-submit-button"
    >
      Review donations
    </button>
  </main>
</template>

<script>
import KingAPhoto from '@/static/king-1.png'
import KingBPhoto from '@/static/king-2.png'
import KingCPhoto from '@/static/king-3.png'

export default {
  data() {
    return {
      kings: [
        { name: 'King A', photo: KingAPhoto },
        { name: 'King B', photo: KingBPhoto },
        { name: 'King C', photo: KingCPhoto }
      ],
      selectedKing: null,
      availableCoins: [
        { id: 1, value: Math.floor(Math.random() * 2) + 1 },
        { id: 2, value: Math.floor(Math.random() * 2) + 1 },
        { id: 3, value: Math.floor(Math.random() * 2) + 1 },
        { id: 4, value: Math.floor(Math.random() * 2) + 1 },
        { id: 5, value: Math.floor(Math.random() * 2) + 1 },
        { id: 6, value: Math.floor(Math.random() * 2) + 1 },
        { id: 7, value: Math.floor(Math.random() * 2) + 1 },
        { id: 8, value: Math.floor(Math.random() * 2) + 1 },
        { id: 9, value: Math.floor(Math.random() * 2) + 1 }
      ],
      donatedCoins: {
        'King A': [],
        'King B': [],
        'King C': []
      }
    }
  },
  computed: {
    canSubmit() {
      return this.availableCoins.length === 0 && this.selectedKing !== null
    }
  },
  methods: {
    selectKing(king) {
      this.selectedKing = king
    },
    donateCoin(king, coin) {
      if (this.selectedKing !== null && this.availableCoins.some(availableCoin => availableCoin.id === coin.id)) {
        this.availableCoins = this.availableCoins.filter(availableCoin => availableCoin.id !== coin.id)
        this.donatedCoins[king.name].push({ king: king.name, coin })
      }
    },
    revokeDonation(king, coin) {
      this.donatedCoins[king.name] = this.donatedCoins[king.name].filter(donation => donation !== coin)
      this.availableCoins.push(coin.coin)
    },
    submitDonation() {
      this.$router.push({ name: 'submit', query: { donatedCoins: JSON.stringify(this.donatedCoins) } })
    }
  }
}
</script>

<style>
.page {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 1rem;
  font-family: Arial, sans-serif;
}

.page h1 {
  margin: 0 0 1.5rem;
  text-align: center;
}

.page-king {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 1rem;
}

.page-king-heading {
  margin: 0 0 1rem;
}

.page-king-name {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 0.5rem;
  color: #333;
  font-size: 1.5rem;
  cursor: pointer;
  background: none;
  border: 0;
  border-radius: 0.5rem;
}

.page-king-name.selected {
  color: #3300ff;
}

.page-king-name:focus-visible,
.page-coin:focus-visible,
.page-donated-coin:focus-visible,
.page-submit-button:focus-visible,
.back-button:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 3px;
}

.page-coins-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  margin-bottom: 1rem;
}

.page-king-photo {
  width: 100px;
  height: 100px;
  object-fit: cover;
}

.page-selected-photo {
  width: 150px;
  height: 150px;
  object-fit: cover;
}

.page-coin,
.page-donated-coin {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 3rem;
  height: 3rem;
  border-radius: 50%;
  margin-right: 1rem;
  font-size: 1rem;
  color: white;
  cursor: pointer;
  border: 0;
}

.page-coin:disabled {
  cursor: not-allowed;
  opacity: 0.55;
}

.page-coin.silver {
  background-color: #aaa9ad;
}

.page-coin.golden {
  background-color: #d4af37;
}

.page-donated-coin.silver_rev {
  background-color: #6f6d78;
}

.page-donated-coin.golden_rev {
  background-color: #ebdaa2;
}

.page-donated-coin {
  background-color: #007bff;
}

.page-submit-button {
  padding: 1rem;
  font-size: 1rem;
  border-radius: 0.5rem;
  background-color: #042907;
  color: white;
  border: none;
  cursor: pointer;
}

.page-submit-button:disabled {
  background-color: #b38a8a;
  cursor: default;
}
</style>
