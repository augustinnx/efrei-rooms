<script setup>
import { ref, computed, onMounted } from 'vue'
import emailLogo from '@/assets/mail.svg'

const teachers = ref([])
const error = ref('')
const loading = ref(true)
const search = ref('')
const selectedSubject = ref('')
const selectedTeacher = ref(null)
const privateLessonHourlyRate = 40
const lessonRequest = ref({ date: '', time: '', duration: 1, message: '' })
const estimatedLessonTotal = computed(
  () => privateLessonHourlyRate * lessonRequest.value.duration
)
const today = new Date()
const minLessonDate = `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}-${String(today.getDate()).padStart(2, '0')}`

// Les profs dont la photo est introuvable : on affiche leurs initiales à la place
const noPhoto = ref({})

onMounted(async () => {
  try {
    const response = await fetch('http://localhost:3000/api/rooms/teachers')
    if (!response.ok) throw new Error('Server error')
    teachers.value = await response.json()
  } catch (e) {
    error.value = 'Unable to load teachers.'
  } finally {
    loading.value = false
  }
})

// "M. Dupont" devient "MD"
function initials(name) {
  return name
    .split(' ')
    .map((word) => word[0])
    .join('')
    .slice(0, 2)
    .toUpperCase()
}

const subjects = computed(() =>
  [...new Set(teachers.value.map((teacher) => teacher.Subject.name))].sort()
)

const filteredTeachers = computed(() => {
  const query = search.value.trim().toLowerCase()
  return teachers.value.filter((teacher) => {
    const matchesSearch =
      !query ||
      teacher.name.toLowerCase().includes(query) ||
      teacher.Subject.name.toLowerCase().includes(query)
    const matchesSubject =
      !selectedSubject.value || teacher.Subject.name === selectedSubject.value
    return matchesSearch && matchesSubject
  })
})

function openLessonRequest(teacher) {
  selectedTeacher.value = teacher
  lessonRequest.value = { date: '', time: '', duration: 1, message: '' }
}

function sendLessonRequest() {
  if (!selectedTeacher.value) return

  const { date, time, duration, message } = lessonRequest.value
  const subject = `Private lesson request - ${selectedTeacher.value.Subject.name}`
  const body = [
    `Hello ${selectedTeacher.value.name},`,
    '',
    'I would like to arrange a private lesson.',
    `Subject: ${selectedTeacher.value.Subject.name}`,
    `Preferred date: ${date}`,
    `Preferred time: ${time}`,
    `Duration: ${duration} hour${duration === 1 ? '' : 's'}`,
    `Rate: ${privateLessonHourlyRate} EUR per hour`,
    `Estimated total: ${estimatedLessonTotal.value} EUR`,
    message ? `What I would like to work on: ${message}` : '',
    '',
    'Please let me know if you are available. No payment is processed online.',
  ]
    .filter(Boolean)
    .join('\n')

  window.location.href = `mailto:${selectedTeacher.value.email}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`
}
</script>

<template>
  <main class="container teachers-page">
    <RouterLink to="/dashboard" class="back-link">← Back to dashboard</RouterLink>

    <header class="teachers-hero">
      <div>
        <p class="eyebrow">EFREI faculty</p>
        <h1>Contact a teacher</h1>
        <p>Find the right subject expert and reach out directly.</p>
      </div>
      <div class="teachers-count">
        <strong>{{ teachers.length }}</strong>
        <span>Teachers available</span>
      </div>
    </header>

    <section class="private-lesson-banner" aria-labelledby="private-lesson-title">
      <div class="private-lesson-icon" aria-hidden="true">✦</div>
      <div>
        <p class="eyebrow">One-to-one support</p>
        <h2 id="private-lesson-title">Need a private lesson?</h2>
        <p>Private lessons cost {{ privateLessonHourlyRate }} €/h. Choose a teacher to get started.</p>
      </div>
      <a href="#teacher-list" class="private-lesson-cta">Find a teacher <span aria-hidden="true">↓</span></a>
    </section>

    <div class="teacher-toolbar card">
      <label class="teacher-search">
        <span>Search</span>
        <input v-model="search" type="search" placeholder="Name or subject" />
      </label>
      <label class="teacher-filter">
        <span>Subject</span>
        <select v-model="selectedSubject">
          <option value="">All subjects</option>
          <option v-for="subject in subjects" :key="subject" :value="subject">{{ subject }}</option>
        </select>
      </label>
    </div>

    <p v-if="error" class="error">{{ error }}</p>

    <div v-if="loading" class="teachers-loading" aria-live="polite">
      <div v-for="n in 3" :key="n" class="teacher-skeleton"></div>
    </div>

    <p v-else-if="filteredTeachers.length === 0" class="teacher-empty card">
      No teacher matches these filters.
    </p>

    <div v-else id="teacher-list" class="teachers-list">
      <article v-for="(teacher, index) in filteredTeachers" :key="teacher.id" class="card teacher-card">
        <div class="teacher-avatar">
          <img
            v-if="!noPhoto[teacher.id]"
            :src="`/teachers/${teacher.id}.jpg`"
            :alt="`Photo of ${teacher.name}`"
            @error="noPhoto[teacher.id] = true"
          />
          <span v-else class="teacher-initials">{{ initials(teacher.name) }}</span>
          <span class="teacher-status" title="Available by email"></span>
        </div>

        <div class="teacher-info">
          <p class="teacher-number">{{ String(index + 1).padStart(2, '0') }}</p>
          <h2>{{ teacher.name }}</h2>
          <span class="teacher-subject">{{ teacher.Subject.name }}</span>
          <span class="teacher-hourly-rate">{{ privateLessonHourlyRate }} €/h for private lessons</span>
        </div>

        <div class="teacher-actions">
          <button type="button" class="teacher-lesson-button" @click="openLessonRequest(teacher)">
            Book a private lesson <span aria-hidden="true">→</span>
          </button>
          <a
            class="teacher-email"
            :href="`mailto:${teacher.email}?subject=Question%20about%20${encodeURIComponent(teacher.Subject.name)}`"
            :title="`Contact ${teacher.name} by email`"
            :aria-label="`Contact ${teacher.name} by email`"
          >
            <img :src="emailLogo" alt="" />
            <span>Email teacher</span>
            <b aria-hidden="true">→</b>
          </a>
        </div>
      </article>
    </div>

    <div v-if="selectedTeacher" class="modal-backdrop" @click.self="selectedTeacher = null">
      <section
        class="modal card private-lesson-modal"
        role="dialog"
        aria-modal="true"
        aria-labelledby="private-lesson-modal-title"
      >
        <header class="private-lesson-modal-header">
          <div class="private-lesson-icon" aria-hidden="true">✦</div>
          <div>
            <p class="eyebrow">PRIVATE LESSON REQUEST</p>
            <h2 id="private-lesson-modal-title">Study with {{ selectedTeacher.name }}</h2>
            <p>{{ selectedTeacher.Subject.name }} · One-to-one session</p>
          </div>
          <button
            type="button"
            class="private-lesson-close"
            aria-label="Close request form"
            @click="selectedTeacher = null"
          >×</button>
        </header>

        <form class="private-lesson-form" @submit.prevent="sendLessonRequest">
          <div class="private-lesson-fields">
            <label>
              Preferred date
              <input v-model="lessonRequest.date" type="date" :min="minLessonDate" required />
            </label>
            <label>
              Preferred time
              <input v-model="lessonRequest.time" type="time" required />
            </label>
            <label class="private-lesson-duration">
              Session length
              <select v-model.number="lessonRequest.duration">
                <option :value="1">1 hour</option>
                <option :value="1.5">1.5 hours</option>
                <option :value="2">2 hours</option>
              </select>
            </label>
            <label class="private-lesson-message">
              What would you like help with? <span>(optional)</span>
              <textarea
                v-model="lessonRequest.message"
                maxlength="500"
                rows="3"
                placeholder="For example: preparing for an exam, reviewing a topic…"
              ></textarea>
            </label>
          </div>

          <div class="private-lesson-price-summary" aria-live="polite">
            <div>
              <span>Hourly rate</span>
              <strong>{{ privateLessonHourlyRate }} €/h</strong>
            </div>
            <div>
              <span>Estimated total</span>
              <strong>{{ estimatedLessonTotal }} €</strong>
            </div>
          </div>

          <p class="private-lesson-note">
            This is an estimate. The request opens an email to the teacher; payment is not collected online.
          </p>

          <footer class="modal-buttons private-lesson-actions">
            <button type="button" class="btn-secondary-button" @click="selectedTeacher = null">Cancel</button>
            <button type="submit">Send lesson request <span aria-hidden="true">→</span></button>
          </footer>
        </form>
      </section>
    </div>
  </main>
</template>