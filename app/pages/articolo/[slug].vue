<template>
  <article v-if="house">
    <NuxtLink to="/" class="back">← Back to the board</NuxtLink>
    <div class="badge">Island 0{{ house.number }}</div>
    <h1>{{ house.title }}</h1>
    <img v-if="house.image" :src="ctfImg(house.image.url, { w: 1200 })" :alt="house.title" class="hero" loading="lazy" decoding="async" />
    <p v-if="house.excerpt" class="excerpt">{{ house.excerpt }}</p>
    <div class="body" v-html="bodyHtml"></div>
    <!-- note a fine articolo ("footnotes", richiesto), font diverso dal corpo — stesso
         trattamento del modal (.modal-footnotes) per coerenza tra le due viste. -->
    <div v-if="footnotesHtml" class="footnotes">
      <p class="footnotes-label">Footnotes</p>
      <div v-html="footnotesHtml"></div>
    </div>
  </article>
  <p v-else-if="pending" class="note">Loading…</p>
  <p v-else class="note">Article not found.</p>
</template>

<script setup lang="ts">
import { renderArticleBody, renderFootnotes } from "../../utils/article";

const route = useRoute();
const { data: house, pending } = await useFetch(`/api/houses/${route.params.slug}`);

// corpo dell'articolo: concatena articleBody + articleBody2/3/4 (un solo articolo diviso su
// più campi Rich Text perché troppo lungo per un campo solo, richiesto) — vedi
// app/utils/article.ts, condiviso con HouseModal.vue.
const bodyHtml = computed(() => renderArticleBody(house.value));
const footnotesHtml = computed(() => renderFootnotes(house.value));
</script>

<style scoped>
article{ max-width: 680px; margin: 0 auto; padding: 40px 24px 80px; font-family: "Valley Sans", -apple-system, "Helvetica Neue", Arial, sans-serif; color:#232019; }
.back{ font-family: "Valley Sans", -apple-system, "Helvetica Neue", Arial, sans-serif; font-size:12px; color:#6b6558; text-decoration:none; }
.badge{ font-family: "Valley Sans", -apple-system, "Helvetica Neue", Arial, sans-serif; font-size:11px; letter-spacing:.1em; text-transform:uppercase; color:#b0a98f; margin-top:20px; }
h1{ font-weight:normal; font-size:32px; margin: 6px 0 24px; }
.hero{ width:100%; border-radius:6px; margin-bottom:24px; filter: drop-shadow(0 10px 16px rgba(15,13,10,.2)); }
/* stesso trattamento dell'estratto nel modal (.modal-excerpt) — coerenza tra le due viste
   dello stesso articolo, richiesta esplicitamente ("formattato come quello nel modal"). */
.excerpt{ font-style:italic; color:#6b6558; font-family: "Valley Sans", -apple-system, "Helvetica Neue", Arial, sans-serif; font-size:17px; margin:0 0 20px; }
.body{ line-height:1.7; font-size:16px; font-family: "Valley Sans", -apple-system, "Helvetica Neue", Arial, sans-serif; }
/* :deep() perché il contenuto di .body arriva via v-html: lo scoping normale non raggiunge
   markup iniettato così — senza :deep() queste regole sarebbero silenziosamente ignorate.
   (In HouseModal.vue invece lo <style> NON è scoped, quindi lì niente :deep.) */
.body :deep(blockquote){ font-family: "Valley Sans", -apple-system, "Helvetica Neue", Arial, sans-serif; margin:20px 0; padding:4px 0 4px 18px; border-left:3px solid #c9a86a; font-style:italic; color:#4a4438; }

/* ---- media incorporati nel Rich Text (immagini/gif/video): dimensione reale, centrati;
   non vengono ingranditi oltre l'originale, ma si restringono se più larghi della colonna.
   Vedi app/utils/article.ts → renderEmbeddedAsset per come nasce il markup .rt-media. */
.body :deep(.rt-media){ margin: 24px 0; text-align: center; }
.body :deep(.rt-media img),
.body :deep(.rt-media video){
  display: block;
  margin: 0 auto;
  width: auto;
  max-width: 100%;
  height: auto;
  border-radius: 4px;
}
.body :deep(.rt-file){ margin: 16px 0; }

/* ---- video YouTube incorporati (link da solo in un paragrafo): 16:9, larghezza colonna ---- */
.body :deep(.rt-video){
  position: relative; width: 100%; aspect-ratio: 16 / 9;
  margin: 24px 0; border-radius: 4px; overflow: hidden; background: #000;
}
.body :deep(.rt-video iframe){
  position: absolute; inset: 0; width: 100%; height: 100%; border: 0;
}

/* ---- testi di canzoni/versi (righe con Shift+Enter): interlinea ridotta ---- */
.body :deep(.rt-verse){ line-height: 1.35; }

/* ---- "protocol font" — stesso meccanismo del modal (mark "Code" nativo di Contentful,
   nessun Content Type nuovo). */
.body :deep(code),
.body :deep(h5){
  font-family: "IBM Plex Mono", "SF Mono", Menlo, Consolas, monospace !important;
  font-weight: 400;
  font-style: normal;
  background: none;
  padding: 0;
  font-size: 14px;
  letter-spacing: .01em;
  margin: 0 0 10px;
  color: #232019;
}

/* ---- note a fine articolo — stesso trattamento del modal (.modal-footnotes). */
.footnotes{
  margin-top: 32px;
  padding-top: 18px;
  border-top: 1px solid rgba(40,30,15,0.16);
}
.footnotes-label{
  font-family: "IBM Plex Mono", "SF Mono", Menlo, Consolas, monospace !important;
  font-size: 11px; letter-spacing:.12em; text-transform:uppercase;
  color:#b0a98f; margin:0 0 10px;
}
.footnotes :deep(p){
  font-family: "IBM Plex Mono", "SF Mono", Menlo, Consolas, monospace !important;
  font-size: 13px; line-height:1.6; color:#6b6558; margin:0 0 8px;
}
.note{ text-align:center; padding:60px 24px; font-family: "Valley Sans", -apple-system, "Helvetica Neue", Arial, sans-serif; color:#6b6558; }

/* ---- Strata: titolo (Heading 1) e sottotitolo/autrice (Heading 2 o 4), EB Garamond centrati ---- */
.body :deep(.rt-title),
.body :deep(.rt-sub){
  font-family: "EB Garamond", Garamond, Georgia, serif;
  text-align: center; color:#232019;
}
.body :deep(h2.rt-title){
  font-family: "EB Garamond", Garamond, Georgia, serif !important;
  font-size: 40px; font-weight: 700; line-height: 1.1;
  letter-spacing: .02em; margin: 8px 0 10px;
}
.body :deep(.rt-sub){ font-size: 19px; line-height: 1.4; margin: 0 0 6px; }

/* ---- "***" = divisione tra gli atti ---- */
.body :deep(.rt-break){ text-align: center; margin: 32px 0; letter-spacing: .3em; }

/* ---- testi pubblicitari / governativi: grassetto maiuscolo, font neutro ---- */
.body :deep(.rt-ad){
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
  font-weight: 700; font-style: normal;
  text-transform: uppercase; letter-spacing: .04em;
}

/* ---- protocollo + messaggio di fine trasmissione: IBM Plex Mono, a sinistra ---- */
.body :deep(.rt-proto){
  font-family: "IBM Plex Mono", "SF Mono", Menlo, Consolas, monospace;
  font-size: 14px; line-height: 1.6; letter-spacing: .01em;
  text-align: left; margin: 0 0 10px;
}
.body :deep(.rt-proto strong){ font-family: inherit; font-weight: 700; }

/* ---- testi pubblicitari / governativi (Heading 3 in Contentful): Helvetica, grassetto, maiuscolo.
   Attenzione: vale per TUTTI gli H3 degli articoli. ---- */
.body :deep(h3){
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
  font-weight: 700; font-style: normal;
  text-transform: uppercase; letter-spacing: .04em;
  font-size: 16px; line-height: 1.4;
  margin: 28px 0 14px;
}
</style>
