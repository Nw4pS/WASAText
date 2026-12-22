<template>
  <div class="emoji-picker-menu shadow border rounded bg-white p-2 text-dark" @click.stop>
    <div v-if="titolo" class="d-flex justify-content-between align-items-center mb-1">
      <span class="small text-muted fw-semibold">{{ titolo }}</span>
    </div>

    <input
      v-if="ricercaAbilitata"
      v-model="filtroEmoji"
      type="text"
      class="form-control form-control-sm mb-2"
      placeholder="Cerca emoji (es. sorriso, cuore, ok)..."
    >

    <div v-if="!filtroEmoji.trim()" class="d-flex justify-content-between gap-1 mb-2 pb-1 border-bottom">
      <button
        v-for="cat in categorie"
        :key="cat.id"
        type="button"
        class="btn btn-sm p-1 border-0 category-btn"
        :class="categoriaAttiva === cat.id ? 'btn-primary' : 'btn-light'"
        :title="cat.titolo"
        @click="categoriaAttiva = cat.id"
      >
        {{ cat.icona }}
      </button>
    </div>

    <div class="emoji-grid d-flex flex-wrap gap-1">
      <button
        v-for="item in emojiFiltrate"
        :key="item.hexcode"
        type="button"
        class="btn btn-sm btn-light p-1 border-0 emoji-picker-btn"
        :title="item.label"
        @click="$emit('seleziona', item.unicode)"
      >
        {{ item.unicode }}
      </button>
      <div v-if="emojiFiltrate.length === 0" class="small text-muted py-2 text-center w-100">
        Nessuna emoji trovata.
      </div>
    </div>
  </div>
</template>

<script>
import emojiData from 'emojibase-data/it/compact.json';

const CATEGORIE_EMOJI = [
  { id: 0, icona: '😀', titolo: 'Smiley ed emozioni' },
  { id: 1, icona: '👋', titolo: 'Persone e corpo' },
  { id: 3, icona: '🐶', titolo: 'Animali e natura' },
  { id: 4, icona: '🍕', titolo: 'Cibo e bevande' },
  { id: 5, icona: '✈️', titolo: 'Viaggi e luoghi' },
  { id: 6, icona: '⚽', titolo: 'Attività' },
  { id: 7, icona: '💡', titolo: 'Oggetti' },
  { id: 8, icona: '🔣', titolo: 'Simboli' },
  { id: 9, icona: '🏳️', titolo: 'Bandiere' },
  { id: 'tutte', icona: '🌐', titolo: 'Tutte le emoji' }
];

function normalizzaTesto(testo) {
  return (testo || '')
    .toLowerCase()
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '');
}

const CATALOGO_EMOJI = emojiData
  .filter(e => e.unicode && e.group !== undefined && e.group !== 2)
  .sort((a, b) => (a.order ?? 99999) - (b.order ?? 99999))
  .map(e => ({
    hexcode: e.hexcode,
    unicode: e.unicode,
    group: e.group,
    label: e.label || '',
    testoRicerca: normalizzaTesto(
      [e.label, ...(Array.isArray(e.tags) ? e.tags : []), e.unicode].join(' ')
    )
  }));

export default {
  name: 'EmojiPickerMenu',
  props: {
    titolo: {
      type: String,
      default: 'Scegli un\'emoji'
    },
    ricercaAbilitata: {
      type: Boolean,
      default: true
    }
  },
  emits: ['seleziona'],
  data() {
    return {
      filtroEmoji: '',
      categoriaAttiva: 0,
      categorie: CATEGORIE_EMOJI
    };
  },
  computed: {
    emojiFiltrate() {
      const queryNorm = normalizzaTesto(this.filtroEmoji).trim();
      if (queryNorm) {
        const parole = queryNorm.split(/\s+/);
        return CATALOGO_EMOJI.filter(item => parole.every(p => item.testoRicerca.includes(p)));
      }
      if (this.categoriaAttiva === 'tutte') {
        return CATALOGO_EMOJI;
      }
      return CATALOGO_EMOJI.filter(item => item.group === this.categoriaAttiva);
    }
  }
};
</script>

<style scoped>
.emoji-picker-menu {
  width: 292px;
  z-index: 1060;
}

.category-btn {
  width: 24px;
  height: 24px;
  line-height: 1;
  font-size: 0.85rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.emoji-grid {
  max-height: 195px;
  overflow-y: auto;
}

.emoji-picker-btn {
  width: 34px;
  height: 34px;
  line-height: 1;
  font-size: 1.15rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.emoji-picker-btn:hover {
  transform: scale(1.18);
  background-color: #e9ecef;
}
</style>
