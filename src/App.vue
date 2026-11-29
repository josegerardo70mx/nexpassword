<script setup lang="ts">
import { computed, onMounted, reactive, ref, watch } from 'vue'

type Language = 'en' | 'es'
type CharacterGroup = 'upper' | 'lower' | 'numbers' | 'symbols'

const language = ref<Language>('en')
const password = ref('')
const revealed = ref(false)
const message = ref('')

const settings = reactive({
  length: 18,
  upper: true,
  lower: true,
  numbers: true,
  symbols: true,
})

const characterSets: Record<CharacterGroup, string> = {
  upper: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ',
  lower: 'abcdefghijklmnopqrstuvwxyz',
  numbers: '0123456789',
  symbols: '!@#$%^&*()-_=+[]{};:,.?',
}

const translations = {
  en: {
    appTag: 'A NEX LAB PROJECT',
    heroKicker: 'PRIVATE BY DESIGN',
    heroLine1: 'Stronger passwords.',
    heroLine2: 'Less effort.',
    heroText: 'Create unique passwords in seconds, with full control over every character.',
    secureBadge: 'Cryptographically secure',
    privacyBadge: 'Generated on your device',
    cardKicker: 'PASSWORD STUDIO',
    cardTitle: 'Your next strong password',
    passwordLabel: 'Generated password',
    show: 'Show password',
    hide: 'Hide password',
    copy: 'Copy password',
    copied: 'Copied to clipboard!',
    copyFailed: 'Clipboard unavailable. Select the password to copy it manually.',
    generated: 'New password generated.',
    generate: 'Generate new password',
    length: 'Password length',
    characters: 'characters',
    optionsTitle: 'Customize characters',
    optionsHelp: 'Select at least one character type.',
    upper: 'Uppercase letters',
    lower: 'Lowercase letters',
    numbers: 'Numbers',
    symbols: 'Symbols',
    strength: 'Estimated strength',
    weak: 'Weak',
    fair: 'Fair',
    strong: 'Strong',
    veryStrong: 'Very strong',
    none: 'Choose at least one character type to generate a password.',
    privacyTitle: 'Your privacy comes first.',
    privacyText: 'Passwords are generated locally with your browser’s secure random number generator. They are never sent to a server or saved by this app.',
    footer: 'NexPassword · Crafted with Vue 3 + TypeScript',
  },
  es: {
    appTag: 'UN PROYECTO DE NEX LAB',
    heroKicker: 'PRIVACIDAD DESDE EL DISEÑO',
    heroLine1: 'Contraseñas más seguras.',
    heroLine2: 'Menos esfuerzo.',
    heroText: 'Crea contraseñas únicas en segundos y controla cada tipo de carácter.',
    secureBadge: 'Seguridad criptográfica',
    privacyBadge: 'Generadas en tu dispositivo',
    cardKicker: 'ESTUDIO DE CONTRASEÑAS',
    cardTitle: 'Tu próxima contraseña segura',
    passwordLabel: 'Contraseña generada',
    show: 'Mostrar contraseña',
    hide: 'Ocultar contraseña',
    copy: 'Copiar contraseña',
    copied: '¡Copiada al portapapeles!',
    copyFailed: 'No se pudo usar el portapapeles. Selecciona la contraseña para copiarla.',
    generated: 'Nueva contraseña generada.',
    generate: 'Generar nueva contraseña',
    length: 'Longitud de la contraseña',
    characters: 'caracteres',
    optionsTitle: 'Personaliza los caracteres',
    optionsHelp: 'Selecciona al menos un tipo de carácter.',
    upper: 'Mayúsculas',
    lower: 'Minúsculas',
    numbers: 'Números',
    symbols: 'Símbolos',
    strength: 'Fortaleza estimada',
    weak: 'Débil',
    fair: 'Regular',
    strong: 'Fuerte',
    veryStrong: 'Muy fuerte',
    none: 'Selecciona al menos un tipo de carácter para generar una contraseña.',
    privacyTitle: 'Tu privacidad es lo primero.',
    privacyText: 'Las contraseñas se generan localmente con el generador aleatorio seguro del navegador. Esta app nunca las envía a un servidor ni las guarda.',
    footer: 'NexPassword · Creado con Vue 3 + TypeScript',
  },
} as const

const t = computed(() => translations[language.value])
const activeSets = computed(() =>
  (Object.keys(characterSets) as CharacterGroup[])
    .filter((group) => settings[group])
    .map((group) => characterSets[group]),
)
const canGenerate = computed(() => activeSets.value.length > 0)

// Rejection sampling avoids the modulo bias of randomValue % max.
function secureRandomInt(max: number): number {
  if (!Number.isSafeInteger(max) || max < 1 || max > 0x100000000) {
    throw new RangeError('Invalid random range')
  }
  const range = 0x100000000
  const limit = Math.floor(range / max) * max
  const values = new Uint32Array(1)
  let number: number
  do {
    crypto.getRandomValues(values)
    number = values[0]!
  } while (number >= limit)
  return number % max
}

function randomCharacter(group: string): string {
  return group[secureRandomInt(group.length)]!
}

function generatePassword(): void {
  settings.length = Math.max(8, Math.min(64, Math.trunc(Number(settings.length) || 18)))
  if (!canGenerate.value) {
    password.value = ''
    message.value = t.value.none
    return
  }

  const groups = activeSets.value
  const allCharacters = groups.join('')
  // Guarantee at least one character from each selected group.
  const characters = groups.map(randomCharacter)
  while (characters.length < settings.length) {
    characters.push(randomCharacter(allCharacters))
  }
  // Secure Fisher–Yates shuffle of the final password.
  for (let i = characters.length - 1; i > 0; i--) {
    const j = secureRandomInt(i + 1)
    ;[characters[i], characters[j]] = [characters[j]!, characters[i]!]
  }
  password.value = characters.join('')
  revealed.value = false
  message.value = t.value.generated
}

async function copyPassword(): Promise<void> {
  if (!password.value) return
  try {
    await navigator.clipboard.writeText(password.value)
    message.value = t.value.copied
  } catch {
    message.value = t.value.copyFailed
  }
}

const strengthLevel = computed(() => {
  if (!canGenerate.value || !password.value) return 0
  const poolSize = activeSets.value.reduce((total, group) => total + group.length, 0)
  // Approximation for a uniformly random password with these character sets.
  const estimatedBits = settings.length * Math.log2(poolSize)
  if (estimatedBits < 45) return 1
  if (estimatedBits < 65) return 2
  if (estimatedBits < 90) return 3
  return 4
})

const strengthText = computed(() => {
  const labels = [t.value.none, t.value.weak, t.value.fair, t.value.strong, t.value.veryStrong]
  return labels[strengthLevel.value]
})

watch(settings, generatePassword, { deep: true })
watch(language, () => { message.value = '' })
onMounted(generatePassword)
</script>

<template>
  <div class="site-shell">
    <header class="topbar container">
      <div class="brand" aria-label="NexPassword">
        <span class="brand-icon" aria-hidden="true">⬡</span>
        <span>Nex<span class="brand-accent">Password</span></span>
      </div>
      <div class="header-right">
        <span class="desktop-tag">{{ t.appTag }}</span>
        <div class="language-switch" aria-label="Language / Idioma">
          <button type="button" :class="{ selected: language === 'en' }" :aria-pressed="language === 'en'" @click="language = 'en'">EN</button>
          <button type="button" :class="{ selected: language === 'es' }" :aria-pressed="language === 'es'" @click="language = 'es'">ES</button>
        </div>
      </div>
    </header>

    <main class="container">
      <section class="hero" aria-labelledby="hero-heading">
        <div class="eyebrow"><span class="dot"></span>{{ t.heroKicker }}</div>
        <h1 id="hero-heading">{{ t.heroLine1 }} <span>{{ t.heroLine2 }}</span></h1>
        <p>{{ t.heroText }}</p>
        <div class="hero-badges">
          <span>✦ {{ t.secureBadge }}</span>
          <span>◈ {{ t.privacyBadge }}</span>
        </div>
      </section>

      <section class="studio" aria-labelledby="studio-heading">
        <div class="studio-heading">
          <div>
            <div class="section-kicker">{{ t.cardKicker }}</div>
            <h2 id="studio-heading">{{ t.cardTitle }}</h2>
          </div>
          <span class="mini-lock" aria-hidden="true">🔒</span>
        </div>

        <div class="output-box">
          <label class="small-label" for="generated-password">{{ t.passwordLabel }}</label>
          <div class="output-row">
            <input id="generated-password" class="password-output" :type="revealed ? 'text' : 'password'" :value="password" readonly autocomplete="off" spellcheck="false" @focus="($event.target as HTMLInputElement).select()" />
            <button class="icon-button" type="button" :disabled="!password" :aria-label="revealed ? t.hide : t.show" :title="revealed ? t.hide : t.show" @click="revealed = !revealed">{{ revealed ? '◉' : '◎' }}</button>
            <button class="copy-button" type="button" :disabled="!password" @click="copyPassword">⧉ <span>{{ t.copy }}</span></button>
          </div>
        </div>

        <div class="strength-heading">
          <span>{{ t.strength }}</span>
          <strong :class="'strength-' + strengthLevel">{{ strengthText }}</strong>
        </div>
        <div class="strength-bars" role="img" :aria-label="t.strength + ': ' + strengthText">
          <span v-for="i in 4" :key="i" :class="{ ['active-' + strengthLevel]: i <= strengthLevel }"></span>
        </div>

        <div class="settings-divider"></div>
        <div class="length-heading">
          <label for="length-slider">{{ t.length }}</label>
          <div class="length-value">{{ settings.length }} <small>{{ t.characters }}</small></div>
        </div>
        <input id="length-slider" v-model.number="settings.length" class="length-slider" type="range" min="8" max="64" step="1" />
        <div class="range-ends"><span>8</span><span>64</span></div>

        <div class="options-heading">
          <h3>{{ t.optionsTitle }}</h3>
          <p>{{ t.optionsHelp }}</p>
        </div>
        <div class="options-grid">
          <label class="option"><input v-model="settings.upper" type="checkbox" /><span>{{ t.upper }}</span><code>A–Z</code></label>
          <label class="option"><input v-model="settings.lower" type="checkbox" /><span>{{ t.lower }}</span><code>a–z</code></label>
          <label class="option"><input v-model="settings.numbers" type="checkbox" /><span>{{ t.numbers }}</span><code>0–9</code></label>
          <label class="option"><input v-model="settings.symbols" type="checkbox" /><span>{{ t.symbols }}</span><code>!@#</code></label>
        </div>

        <button class="generate-button" type="button" :disabled="!canGenerate" @click="generatePassword"><span aria-hidden="true">↻</span> {{ t.generate }}</button>
        <p class="action-message" role="status" aria-live="polite">{{ message }}</p>
      </section>

      <aside class="privacy-note"><span class="privacy-icon" aria-hidden="true">♢</span><div><h3>{{ t.privacyTitle }}</h3><p>{{ t.privacyText }}</p></div></aside>
    </main>
    <footer class="footer">{{ t.footer }}</footer>
  </div>
</template>
