<template>
  <div class="modal-overlay" @click.self="$emit('chiudi')">
    <div class="modal-content card p-4 shadow">
      <div class="d-flex justify-content-between align-items-center mb-3">
        <h5 class="m-0 fw-bold">Crea un nuovo gruppo</h5>
        <button
          type="button"
          class="btn-close"
          aria-label="Chiudi"
          @click="$emit('chiudi')"
        />
      </div>

      <!-- Avatar Foto Gruppo (opzionale) -->
      <div class="my-2 d-flex flex-column align-items-center">
        <div
          class="position-relative group-pic-wrapper mb-2"
          title="Clicca per scegliere l'immagine del gruppo (opzionale)"
          @click="apriSelettoreFoto"
        >
          <img
            v-if="fotoGruppo"
            :src="fotoGruppo"
            class="rounded-circle shadow-sm border group-img"
            alt="Foto Gruppo"
          >
          <div
            v-else
            class="rounded-circle bg-primary text-white d-flex justify-content-center align-items-center shadow-sm group-placeholder"
          >
            {{ nomeGruppo.trim() ? nomeGruppo.trim().charAt(0).toUpperCase() : '?' }}
          </div>
          <div class="group-pic-overlay rounded-circle d-flex justify-content-center align-items-center">
            <span class="small text-white fw-bold">{{ fotoGruppo ? 'Cambia' : 'Scegli' }}</span>
          </div>
        </div>

        <input
          ref="fileInputGruppo"
          type="file"
          accept="image/*"
          class="d-none"
          @change="selezionaFotoGruppo"
        >
        <div class="d-flex gap-2">
          <button
            type="button"
            class="btn btn-sm btn-outline-secondary"
            :disabled="inCreazione"
            @click="apriSelettoreFoto"
          >
            {{ fotoGruppo ? 'Cambia foto gruppo' : 'Aggiungi foto (opzionale)' }}
          </button>
          <button
            v-if="fotoGruppo"
            type="button"
            class="btn btn-sm btn-outline-danger"
            :disabled="inCreazione"
            @click="rimuoviFotoGruppo"
          >
            Rimuovi
          </button>
        </div>
      </div>

      <!-- Feedback Errore -->
      <div v-if="messaggioErrore" class="alert alert-danger py-1 px-2 small mb-2 text-start">
        {{ messaggioErrore }}
      </div>
      
      <!-- Nome del gruppo -->
      <div class="mb-3">
        <label class="form-label fw-bold">Nome del gruppo</label>
        <input 
          v-model="nomeGruppo" 
          type="text" 
          class="form-control" 
          placeholder="Es. Fantacalcio" 
        />
      </div>

      <!-- Ricerca contatti -->
      <div class="mb-3">
        <label class="form-label fw-bold">Cerca o seleziona utenti da aggiungere</label>
        <input 
          v-model="queryRicerca" 
          @input="gestisciInputRicerca" 
          type="text" 
          class="form-control" 
          placeholder="Filtra per username..." 
        />
      </div>

      <!-- Box con l'elenco dei contatti disponibili -->
      <label class="form-label small text-muted">Contatti disponibili (clicca per aggiungere):</label>
      <div class="border rounded p-2 bg-light mb-3 utenti-box">
        <div v-if="caricamento" class="text-muted small p-1">
          Caricamento contatti in corso...
        </div>
        <div v-else-if="contattiFiltrati.length === 0" class="text-muted small p-1 fst-italic">
          Nessun contatto disponibile o corrispondente alla ricerca.
        </div>
        
        <!-- Pulsanti dei contatti -->
        <button
          v-for="u in contattiFiltrati"
          :key="u.username"
          type="button"
          @click="selezionaUtente(u.username)"
          class="btn btn-sm btn-outline-primary m-1"
        >
          + {{ u.username }}
        </button>
      </div>

      <!-- Membri selezionati -->
      <div class="mb-3">
        <label class="form-label small fw-bold">Membri selezionati ({{ membriSelezionati.length }}):</label>
        <div>
          <span v-if="membriSelezionati.length === 0" class="text-muted small fst-italic">
            Nessun membro ancora selezionato.
          </span>
          <span 
            v-for="(m, i) in membriSelezionati" 
            :key="m" 
            class="badge bg-primary me-1 p-2"
          >
            {{ m }}
            <span role="button" @click="rimuoviMembro(i)" class="ms-1 fw-bold">&times;</span>
          </span>
        </div>
      </div>

      <!-- Pulsanti Azione -->
      <div class="d-flex justify-content-end gap-2 mt-2">
        <button type="button" @click="$emit('chiudi')" class="btn btn-secondary btn-sm">
          Annulla
        </button>
        <button 
          type="button" 
          @click="confermaCreazione" 
          class="btn btn-success btn-sm"
          :disabled="!nomeGruppo.trim() || membriSelezionati.length === 0 || inCreazione"
        >
          {{ inCreazione ? 'Creazione...' : 'Crea Gruppo' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script>
import api from '../services/axios.js';

export default {
  name: 'NewGroupModal',
  props: {
    mioUsername: {
      type: String,
      default: ''
    }
  },
  emits: ['chiudi', 'fatto'],
  data() {
    return {
      nomeGruppo: '',
      fotoGruppo: '',
      queryRicerca: '',
      tuttiGliUtenti: [],
      membriSelezionati: [],
      caricamento: false,
      inCreazione: false,
      messaggioErrore: '',
      timerRicerca: null
    };
  },
  computed: {
    utenteLoggato() {
      return this.mioUsername || localStorage.getItem('username') || '';
    },
    contattiFiltrati() {
      return this.tuttiGliUtenti.filter(u => {
        const username = u.username || u.Username;
        if (!username) return false;
        const nonEMeStesso = username.toLowerCase() !== this.utenteLoggato.toLowerCase();
        const nonAncoraScelto = !this.membriSelezionati.includes(username);
        return nonEMeStesso && nonAncoraScelto;
      });
    }
  },
  methods: {
    apriSelettoreFoto() {
      this.$refs.fileInputGruppo.click();
    },
    selezionaFotoGruppo(event) {
      const file = event.target.files[0];
      if (!file) return;

      this.messaggioErrore = '';
      const reader = new FileReader();
      reader.onload = () => {
        this.fotoGruppo = reader.result;
        event.target.value = '';
      };
      reader.onerror = () => {
        this.messaggioErrore = "Errore durante la lettura del file immagine.";
        event.target.value = '';
      };
      reader.readAsDataURL(file);
    },
    rimuoviFotoGruppo() {
      this.fotoGruppo = '';
      this.messaggioErrore = '';
    },
    // Ricerca contatti con Debounce di 300ms anti-race condition
    gestisciInputRicerca() {
      if (this.timerRicerca) clearTimeout(this.timerRicerca);
      this.timerRicerca = setTimeout(() => {
        this.eseguiRicerca();
      }, 300);
    },
    // Chiama GET /users (con o senza parametro username)
    async eseguiRicerca() {
      this.caricamento = true;
      try {
        const q = this.queryRicerca.trim();
        const url = q ? `/users?username=${encodeURIComponent(q)}` : '/users';
        const res = await api.get(url);
        this.tuttiGliUtenti = Array.isArray(res.data?.users) ? res.data.users : [];
      } catch (err) {
        console.error("Errore nel recupero utenti per gruppo:", err);
      } finally {
        this.caricamento = false;
      }
    },
    selezionaUtente(username) {
      if (!this.membriSelezionati.includes(username)) {
        this.membriSelezionati.push(username);
      }
    },
    rimuoviMembro(indice) {
      this.membriSelezionati.splice(indice, 1);
    },
    async confermaCreazione() {
      this.messaggioErrore = '';
      this.inCreazione = true;
      try {
        const res = await api.post('/groups', {
          name: this.nomeGruppo.trim(),
          members: this.membriSelezionati
        });

        if (this.fotoGruppo && res.data && res.data.id) {
          await api.put(`/groups/${res.data.id}/photo`, {
            picture: this.fotoGruppo
          });
        }

        this.$emit('fatto');
      } catch (err) {
        this.messaggioErrore = "Errore durante la creazione del gruppo.";
        console.error(err);
      } finally {
        this.inCreazione = false;
      }
    }
  },
  mounted() {
    // Carica immediatamente tutti gli utenti appena il modale viene aperto
    this.eseguiRicerca();
  },
  beforeUnmount() {
    if (this.timerRicerca) clearTimeout(this.timerRicerca);
  }
};
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background-color: rgba(0, 0, 0, 0.55);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1050;
}
.modal-content {
  width: 450px;
  max-width: 95%;
  background-color: #ffffff !important;
  color: #212529 !important;
  border: none;
  max-height: 90vh;
  overflow-y: auto;
}
.utenti-box {
  min-height: 52px;
  max-height: 140px;
  overflow-y: auto;
  background-color: #f8f9fa !important;
  border: 1px solid #ced4da !important;
}
.group-pic-wrapper {
  width: 90px;
  height: 90px;
  cursor: pointer;
}
.group-img {
  width: 90px;
  height: 90px;
  object-fit: cover;
}
.group-placeholder {
  width: 90px;
  height: 90px;
  font-size: 2.2rem;
  font-weight: bold;
}
.group-pic-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.45);
  opacity: 0;
  transition: opacity 0.2s ease-in-out;
}
.group-pic-wrapper:hover .group-pic-overlay {
  opacity: 1;
}
</style>