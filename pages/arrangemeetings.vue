<script setup>
import { ref } from 'vue'

// Form data
const meetingForm = ref({
  title: '',
  description: '',
  participants: [],
  date: null,
  time: null,
  venue: '',
  mode: 'Offline',         // Online or Offline
  meetingLink: '',         // For Online mode
  whatsappNumber: '',      // Optional future feature
})

const participantOptions = ['Students', 'Professors', 'CRs']
const modeOptions = ['Offline', 'Online']

// Save meeting (future backend API integration)
const saveMeeting = () => {
  if (!meetingForm.value.title || !meetingForm.value.date || !meetingForm.value.time || !meetingForm.value.venue) {
    alert('Please fill in all required fields (Title, Date, Time, Venue)')
    return
  }
  alert('Meeting arranged successfully!')
}

// Send to WhatsApp
const sendToWhatsapp = () => {
  if (!meetingForm.value.whatsappNumber) {
    alert('Please enter WhatsApp number')
    return
  }
  const msg = `📢 Meeting Notice\n\n📌 Topic: ${meetingForm.value.title}\n👥 Participants: ${meetingForm.value.participants.join(', ')}\n📅 Date: ${meetingForm.value.date}\n🕒 Time: ${meetingForm.value.time}\n📍 Venue: ${meetingForm.value.venue}\n🎯 Mode: ${meetingForm.value.mode}${meetingForm.value.mode === 'Online' && meetingForm.value.meetingLink ? `\n🔗 Link: ${meetingForm.value.meetingLink}` : ''}\n📝 Details: ${meetingForm.value.description}`
  const url = `https://wa.me/${meetingForm.value.whatsappNumber}?text=${encodeURIComponent(msg)}`
  window.open(url, '_blank')
}
</script>

<template>
  <div class="pa-6">
    <VCard max-width="850" class="mx-auto pa-6">
      <VCardTitle class="text-h5">📅 Arrange Meeting</VCardTitle>
      <VCardSubtitle class="mb-4">
        Dean can schedule meetings for Students, Professors, or CRs.
      </VCardSubtitle>

      <VForm @submit.prevent="saveMeeting">
        <VRow>
          <!-- Meeting Title -->
          <VCol cols="12">
            <VTextField
              v-model="meetingForm.title"
              label="Meeting Title"
              placeholder="e.g. Semester Review Meeting"
              required
            />
          </VCol>

          <!-- Description -->
          <VCol cols="12">
            <VTextarea
              v-model="meetingForm.description"
              label="Description / Agenda"
              placeholder="Write the meeting agenda here..."
              rows="3"
            />
          </VCol>

          <!-- Participants -->
          <VCol cols="12" sm="6">
            <VSelect
              v-model="meetingForm.participants"
              :items="participantOptions"
              label="Participants"
              multiple
              chips
              clearable
            />
          </VCol>

          <!-- Date -->
          <VCol cols="12" sm="3">
            <VTextField
              v-model="meetingForm.date"
              label="Date"
              type="date"
              required
            />
          </VCol>

          <!-- Time -->
          <VCol cols="12" sm="3">
            <VTextField
              v-model="meetingForm.time"
              label="Time"
              type="time"
              required
            />
          </VCol>

          <!-- Venue -->
          <VCol cols="12" sm="6">
            <VTextField
              v-model="meetingForm.venue"
              label="Venue"
              placeholder="e.g. Conference Hall / Room 101"
              required
            />
          </VCol>

          <!-- Mode (Online / Offline) -->
          <VCol cols="12" sm="6">
            <VSelect
              v-model="meetingForm.mode"
              :items="modeOptions"
              label="Mode"
            />
          </VCol>

          <!-- Meeting Link (Visible only if Online) -->
          <VCol cols="12" v-if="meetingForm.mode === 'Online'">
            <VTextField
              v-model="meetingForm.meetingLink"
              label="Meeting Link"
              placeholder="e.g. Zoom/Google Meet/MS Teams link"
            />
          </VCol>

          <!-- WhatsApp Number (Optional) -->
          <VCol cols="12">
            <VTextField
              v-model="meetingForm.whatsappNumber"
              label="WhatsApp Number (optional)"
              placeholder="e.g. 919876543210"
              prefix="+"
            />
          </VCol>

          <!-- Buttons -->
          <VCol cols="12" class="d-flex justify-end gap-2">
            <VBtn color="primary" type="submit">Save Meeting</VBtn>
            <VBtn color="success" @click="sendToWhatsapp">Send to WhatsApp</VBtn>
          </VCol>
        </VRow>
      </VForm>
    </VCard>

    <!-- Preview Section -->
    <VCard class="mt-6 mx-auto pa-4" max-width="850" outlined v-if="meetingForm.title">
      <VCardTitle class="text-h6">📋 Meeting Preview</VCardTitle>
      <VCardText>
        <p><strong>Topic:</strong> {{ meetingForm.title }}</p>
        <p><strong>Participants:</strong> {{ meetingForm.participants.join(', ') }}</p>
        <p><strong>Date:</strong> {{ meetingForm.date }}</p>
        <p><strong>Time:</strong> {{ meetingForm.time }}</p>
        <p><strong>Venue:</strong> {{ meetingForm.venue }}</p>
        <p><strong>Mode:</strong> {{ meetingForm.mode }}</p>
        <p v-if="meetingForm.mode === 'Online' && meetingForm.meetingLink"><strong>Link:</strong> {{ meetingForm.meetingLink }}</p>
        <p><strong>Description:</strong> {{ meetingForm.description }}</p>
      </VCardText>
    </VCard>
  </div>
</template>

<style scoped>
.gap-2 {
  gap: 8px;
}
</style>
