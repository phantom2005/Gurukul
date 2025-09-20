<script setup>
import { ref, watch, onUnmounted, nextTick } from 'vue'

const attendanceForm = ref({
  department: '',
  year: '',
  type: '',
  location: '',
  section: [],
  title: '',
  qrDuration: 3,
  qrRefreshInterval: 5,
})

const form = ref(null) // Template ref for the form
const qrContainer = ref(null) // Template ref for the QR code container

const departments = ['CSE-AI', 'CSE-AIML']
const years = ['1st Year', '2nd Year', '3rd Year', '4th Year']
const locations = ['A-Block', 'B-Block', 'Library', 'Football Ground', 'Club Room']
const types = ['Event', 'Session', 'Meeting', 'Seminar']
const qrDurations = [
  { text: '1 Minute', value: 1 },
  { text: '2 Minutes', value: 2 },
  { text: '3 Minutes', value: 3 },
  { text: '5 Minutes', value: 5 },
  { text: '10 Minutes', value: 10 },
]
const qrRefreshIntervals = [
  { text: '5 Seconds', value: 5 },
  { text: '7 Seconds', value: 7 },
  { text: '10 Seconds', value: 10 },
]

const sections = ref([])
const showQrAndList = ref(false)
const studentList = ref([])
const isDisplayingQr = ref(false)
const isSaving = ref(false)
const qrData = ref('')
const timeRemaining = ref(0)
let timer = null
let qrInterval = null

watch([() => attendanceForm.value.department, () => attendanceForm.value.year], () => {
  if (attendanceForm.value.department && attendanceForm.value.year) {
    const departmentCode = attendanceForm.value.department === 'CSE-AI' ? 'AI' : 'AIML'
    const yearCode = attendanceForm.value.year.charAt(0)
    sections.value = [`${departmentCode}-${yearCode}A`, `${departmentCode}-${yearCode}B`, `${departmentCode}-${yearCode}C`]
  } else {
    sections.value = []
  }
  attendanceForm.value.section = []
})

const generateRandomQrData = () => {
  const characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789'
  let result = ''
  for (let i = 0; i < 9; i++) {
    result += characters.charAt(Math.floor(Math.random() * characters.length))
  }
  return `GURUKUL-${result}`
}

const startQrTimer = () => {
  timeRemaining.value = attendanceForm.value.qrDuration * 60
  timer = setInterval(() => {
    if (timeRemaining.value > 0) {
      timeRemaining.value--
    } else {
      clearInterval(timer)
      clearInterval(qrInterval)
      showQrAndList.value = false
      alert('QR Code session has ended.')
    }
  }, 1000)
}

const formatTime = (seconds) => {
  const minutes = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${minutes.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`
}

const fetchStudents = async () => {
  isDisplayingQr.value = true
  await new Promise(resolve => setTimeout(resolve, 1000))
  
  const allStudents = []
  attendanceForm.value.section.forEach(section => {
    allStudents.push(
      { id: `${section}-1`, name: `Student A from ${section}`, rollNo: 'S001', present: false },
      { id: `${section}-2`, name: `Student B from ${section}`, rollNo: 'S002', present: false },
      { id: `${section}-3`, name: `Student C from ${section}`, rollNo: 'S003', present: false },
    )
  })
  studentList.value = allStudents
  isDisplayingQr.value = false
}

const displayQr = async () => {
  if (!attendanceForm.value.department || !attendanceForm.value.year || !attendanceForm.value.type || !attendanceForm.value.location || attendanceForm.value.section.length === 0) {
    alert('Please complete all form fields.')
    return
  }
  
  await fetchStudents()
  showQrAndList.value = true
  qrData.value = generateRandomQrData()
  startQrTimer()
  
  qrInterval = setInterval(() => {
    qrData.value = generateRandomQrData()
  }, attendanceForm.value.qrRefreshInterval * 1000)

  await nextTick()
  qrContainer.value.scrollIntoView({ behavior: 'smooth', block: 'center' })
}

const saveAttendance = async () => {
  const presentStudents = studentList.value.filter(s => s.present)
  if (presentStudents.length === 0) {
    alert('Please mark at least one student present before saving.')
    return
  }
  isSaving.value = true
  await new Promise(resolve => setTimeout(resolve, 1500))
  console.log('Attendance saved for:', presentStudents)
  alert('Attendance saved successfully!')
  isSaving.value = false
  clearInterval(timer)
  clearInterval(qrInterval)
  showQrAndList.value = false
  attendanceForm.value = {
    department: '',
    year: '',
    type: '',
    location: '',
    section: [],
    title: '',
    qrDuration: 3,
    qrRefreshInterval: 5,
  }
}

onUnmounted(() => {
  clearInterval(timer)
  clearInterval(qrInterval)
})
</script>

<template>
  <VContainer>
    <VCard title="Configure Attendance Session" class="mb-6">
      <VCardText>
        <VForm ref="form" @submit.prevent="displayQr">
          <VRow class="py-6">
            <VCol cols="12" md="6">
              <VSelect
                v-model="attendanceForm.department"
                label="Department"
                :items="departments"
                prepend-inner-icon="bx-sitemap"
                :rules="[v => !!v || 'Department is required']"
                required
              />
            </VCol>
            <VCol cols="12" md="6">
              <VSelect
                v-model="attendanceForm.year"
                label="Year"
                :items="years"
                prepend-inner-icon="bx-calendar"
                :rules="[v => !!v || 'Year is required']"
                required
              />
            </VCol>
            <VCol cols="12" md="6">
              <VSelect
                v-model="attendanceForm.type"
                label="Attendance Type"
                :items="types"
                prepend-inner-icon="bx-calendar-event"
                :rules="[v => !!v || 'Attendance type is required']"
                required
              />
            </VCol>
            <VCol cols="12" md="6">
              <VSelect
                v-model="attendanceForm.location"
                label="Location"
                :items="locations"
                prepend-inner-icon="bx-map"
                :rules="[v => !!v || 'Location is required']"
                required
              />
            </VCol>
            <VCol cols="12" md="6">
              <VSelect
                v-model="attendanceForm.section"
                label="Section"
                :items="sections"
                multiple
                chips
                prepend-inner-icon="bx-group"
                :disabled="!attendanceForm.department || !attendanceForm.year"
                :rules="[v => (v && v.length > 0) || 'Section is required']"
                required
              />
            </VCol>
            <VCol cols="12" md="6">
              <VSelect
                v-model="attendanceForm.qrDuration"
                label="QR Code Duration"
                :items="qrDurations"
                item-title="text"
                item-value="value"
                prepend-inner-icon="bx-timer"
                :rules="[v => !!v || 'Duration is required']"
                required
              />
            </VCol>
            <VCol cols="12" md="6">
              <VSelect
                v-model="attendanceForm.qrRefreshInterval"
                label="QR Refresh Interval"
                :items="qrRefreshIntervals"
                item-title="text"
                item-value="value"
                prepend-inner-icon="bx-rotate-right"
                :rules="[v => !!v || 'Refresh interval is required']"
                required
              />
            </VCol>
            <VCol cols="12" md="6">
              <VTextField
                v-model="attendanceForm.title"
                label="Event/Session Title (Optional)"
                placeholder="e.g., Q&A Session"
                prepend-inner-icon="bx-pencil"
              />
            </VCol>
            
            <VCol cols="12">
              <VBtn 
                block 
                type="submit" 
                color="primary" 
                :loading="isDisplayingQr"
                :disabled="isDisplayingQr"
              >
                {{ showQrAndList ? 'Display Again' : 'Display QR Code' }}
              </VBtn>
            </VCol>
          </VRow>
        </VForm>
      </VCardText>
    </VCard>

    <VCard v-if="showQrAndList" title="Scan QR or Take Manual Attendance" class="mt-6" ref="qrContainer">
      <VCardText class="d-flex flex-column align-center">
        <div class="mb-4">
          <p class="text-h6 text-center">
            QR Code active for: 
            <span class="font-weight-bold text-primary">{{ formatTime(timeRemaining) }}</span>
          </p>
        </div>
        
        <div class="qr-code-container pa-4 border rounded">
          <img :src="`https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=${qrData}`" alt="Dynamic QR Code" />
          <p class="text-caption mt-2">Students can scan this QR code to mark their attendance.</p>
        </div>
      </VCardText>
      
      <VDivider class="my-4" />

      <VCardText>
        <p class="text-h6 mb-4">Manual Attendance</p>
        <VList lines="one">
          <VListItem
            v-for="student in studentList"
            :key="student.id"
            :title="student.name"
            :subtitle="`Roll No: ${student.rollNo}`"
          >
            <template #append>
              <VCheckbox v-model="student.present" />
            </template>
          </VListItem>
        </VList>
      </VCardText>
    </VCard>

    <div v-if="showQrAndList" class="d-flex justify-center mt-6">
      <VBtn 
        color="success" 
        size="large" 
        @click="saveAttendance"
        :loading="isSaving"
        :disabled="isSaving"
      >
        Save Attendance
      </VBtn>
    </div>
  </VContainer>
</template>
