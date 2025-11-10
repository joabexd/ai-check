<template>
  <v-container>
    <h1>Fila de Verificação</h1>

    <v-row class="mt-2">
      <v-col
        v-for="(analise, index) in analises"
        :key="index"
        cols="12"
        sm="6"
        md="4"
        lg="4"
      >
        <v-card class="pa-4 d-flex flex-column" flat min-height="500px">
          <v-card-title class="flex-column align-start pa-0 mb-2">
            <div class="text-h6 text-wrap mb-2">
              {{ analise.tituloDaNoticia }}
            </div>
            <v-chip
              :color="getRiskColor(analise.resultados.score)"
              text-color="white"
              variant="flat"
              size="small"
            >
              {{ getRiskTxt(analise.resultados.score) }} PRIORIDADE
            </v-chip>
          </v-card-title>

          <v-card-text class="pa-0">
            <div class="d-flex flex-column ga-4">
              <!-- Score de risco -->
              <div>
                <div class="d-flex align-center justify-space-between mb-1">
                  <span class="text-subtitle-2">Score de risco</span>
                  <span class="text-subtitle-2 font-weight-medium">
                    {{ analise.resultados.score }}%
                  </span>
                </div>
                <v-progress-linear
                  :model-value="analise.resultados.score"
                  :color="getRiskColor(analise.resultados.score)"
                  height="10"
                  rounded
                />
              </div>

              <!-- Status e fonte -->
              <div class="d-flex flex-wrap ga-4">
                <div class="d-flex align-center ga-2">
                  <span class="text-caption text-medium-emphasis"
                    >Requisitado em:
                    {{ formatDate(analise.dataSolicitacao) }}</span
                  >
                </div>

                <div class="d-flex align-center ga-2">
                  <v-icon
                    icon="mdi-source-branch"
                    size="18"
                    class="text-medium-emphasis"
                  />
                  <span class="text-body-2"
                    >Fonte: {{ getURL(analise.fonteDoConteudo) }}</span
                  >
                  <v-divider vertical class="mx-2" />
                  <span class="text-body-2 text-medium-emphasis">{{
                    getPhone(analise.numeroUsuario)
                  }}</span>
                </div>
              </div>
            </div>
          </v-card-text>

          <!-- Ações sempre no rodapé -->
          <v-card-actions class="pa-0 mt-auto">
            <v-spacer />
            <v-btn
              @click="openAnalise(analise)"
              color="primary"
              prepend-icon="mdi-magnify"
            >
              Analisar
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="analiseDialog" max-width="500px">
      <v-card class="pa-4 d-flex flex-column" flat min-height="500px">
        <v-card-title class="px-0 d-flex align-center justify-space-between">
          <span class="text-h6">Detalhes da Análise</span>
          <v-btn
            icon="mdi-close"
            variant="text"
            @click="analiseDialog = false"
          />
        </v-card-title>
        <v-card-text class="pa-0">
          <div class="d-flex flex-column ga-4">
            <div>
              <span class="text-subtitle-2 text-medium-emphasis"
                >Conteúdo analisado</span
              >
              <v-sheet
                class="pa-3 mt-2 rounded"
                color="grey-lighten-4"
                max-height="200"
                style="overflow-y: auto"
              >
                <p class="text-body-2 text-wrap">
                  {{ analiseSelecionada.conteudoAnalisado }}
                </p>
              </v-sheet>
            </div>

            <div>
              <span class="text-subtitle-2 text-medium-emphasis"
                >Reasoning</span
              >
              <v-sheet
                class="pa-3 mt-2 rounded"
                color="grey-lighten-3"
                max-height="200"
                style="overflow-y: auto"
              >
                <p class="text-body-2 text-wrap">
                  {{ analiseSelecionada.resultados?.reasoning }}
                </p>
              </v-sheet>
            </div>

            <!-- Score de risco -->
            <div>
              <div class="d-flex align-center justify-space-between mb-1">
                <span class="text-subtitle-2">Score de risco</span>
                <span class="text-subtitle-2 font-weight-medium">
                  {{ analiseSelecionada.resultados.score }}%
                </span>
              </div>
              <v-progress-linear
                :model-value="analiseSelecionada.resultados.score"
                :color="getRiskColor(analiseSelecionada.resultados.score)"
                height="10"
                rounded
              />
            </div>

            <!-- Status e fonte -->
            <div class="d-flex flex-wrap ga-4">
              <div class="d-flex align-center ga-2">
                <span class="text-caption text-medium-emphasis">
                  Requisitado em:
                  {{ formatDate(analiseSelecionada.dataSolicitacao) }}</span
                >
                <v-divider vertical class="mx-2" />
                <span class="text-body-2 text-medium-emphasis">
                  {{ getPhone(analiseSelecionada.numeroUsuario) }}
                </span>
              </div>

              <div class="d-flex align-center ga-2">
                <v-icon
                  icon="mdi-source-branch"
                  size="18"
                  class="text-medium-emphasis"
                />
                <a
                  :href="analiseSelecionada.fonteDoConteudo"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-body-2 text-decoration-none"
                >
                  Fonte: {{ analiseSelecionada.fonteDoConteudo }}
                </a>
              </div>
            </div>
          </div>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref } from "vue";
import analise1 from "@/assets/analises/1.json";
import analise2 from "@/assets/analises/2.json";
import analise3 from "@/assets/analises/3.json";
import analise4 from "@/assets/analises/4.json";

const analises = [analise1, analise2, analise3, analise4];
const analiseSelecionada = ref({});
const analiseDialog = ref(false);

const getRiskColor = (risk) => {
  if (risk >= 70) return "red";
  if (risk >= 40) return "yellow";
  return "green";
};

const getRiskTxt = (risk) => {
  if (risk >= 70) return "ALTA";
  if (risk >= 40) return "MÉDIA";
  return "BAIXA";
};

const getURL = (url) => {
  if (!url) return "";
  // adiciona https:// se não tiver
  const normalizada = url.startsWith("http") ? url : `https://${url}`;
  const dominio = new URL(normalizada).hostname.split(".");
  return dominio.slice(-2).join(".");
};

const getPhone = (phone) => {
  return phone.split("@")[0];
};

const formatDate = (isoString) => {
  const data = new Date(isoString);
  return data.toLocaleString("pt-BR", {
    day: "2-digit",
    month: "2-digit",
    year: "numeric",
    hour: "2-digit",
    minute: "2-digit",
  });
};

const openAnalise = (analise) => {
  analiseSelecionada.value = analise;
  analiseDialog.value = true;
};
</script>
