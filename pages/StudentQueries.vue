<script setup>
import { ref } from 'vue'

const studentQueries = ref([
  { id: 1, subject: 'Course Material Access Issue', from: 'John Doe', department: 'Computer Science', date: '2025-09-01', status: 'Pending', details: 'I cannot access the lecture slides for the Data Structures course. The link seems to be broken.' },
  { id: 2, subject: 'Exam Timetable Conflict', from: 'Jane Smith', department: 'Physics', date: '2025-08-28', status: 'Pending', details: 'My final exams for Physics and Chemistry are scheduled at the same time. Can this be resolved?' },
  { id: 3, subject: 'Internship Recommendation Letter', from: 'Peter Jones', department: 'Electrical Engineering', date: '2025-08-25', status: 'Resolved', details: 'I need a recommendation letter for my internship application. The deadline is next week.' },
  { id: 4, subject: 'Feedback on Cafeteria Service', from: 'Olivia Wilson', department: 'Civil Engineering', date: '2025-08-20', status: 'Rejected', details: 'The cafeteria food quality has been poor recently and needs improvement.' },
])

const headers = [
  { title: 'Subject', key: 'subject' },
  { title: 'From', key: 'from' },
  { title: 'Department', key: 'department' },
  { title: 'Date', key: 'date' },
  { title: 'Status', key: 'status' },
  { title: 'Actions', key: 'actions', sortable: false },
]

const dialogVisible = ref(false)
const selectedQuery = ref(null)

const viewQuery = (item) => {
  selectedQuery.value = item
  dialogVisible.value = true
}

const updateStatus = (item, newStatus) => {
  item.status = newStatus
}

const deleteQuery = (itemId) => {
  const index = studentQueries.value.findIndex(q => q.id === itemId)
  if (index !== -1) {
    studentQueries.value.splice(index, 1)
  }
}

const sendEmail = (email) => {
  window.location.href = `mailto:${email}`
}

const forwardQuery = (item) => {
  console.log(`Forwarding query from ${item.from} to higher authority.`)
}
</script>

<template>
  <VCard>
    <VCardTitle class="d-flex align-center">
      Student Queries
      <VSpacer />
      <VBtn icon="mdi-refresh" @click="() => {}" />
    </VCardTitle>

    <VCardText>
      <VTable>
        <thead>
          <tr>
            <th v-for="header in headers" :key="header.key">
              {{ header.title }}
            </th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in studentQueries" :key="item.id">
            <td>{{ item.subject }}</td>
            <td>{{ item.from }}</td>
            <td>{{ item.department }}</td>
            <td>{{ item.date }}</td>
            <td>
              <VChip :color="item.status === 'Pending' ? 'warning' : item.status === 'Resolved' ? 'success' : 'error'">
                {{ item.status }}
              </VChip>
            </td>
            <td>
              <VMenu>
                <template #activator="{ props }">
                  <VBtn variant="tonal" v-bind="props">Actions</VBtn>
                </template>
                <VList>
                  <VListItem @click="viewQuery(item)">
                    <VListItemTitle>View Details</VListItemTitle>
                  </VListItem>
                  <VListItem @click="sendEmail('mailto:placeholder@email.com')">
                    <VListItemTitle>Send Email</VListItemTitle>
                  </VListItem>
                  <VListItem @click="forwardQuery(item)">
                    <VListItemTitle>Forward</VListItemTitle>
                  </VListItem>
                  <VDivider class="my-1" />
                  <VListItem @click="updateStatus(item, 'Pending')">
                    <VListItemTitle>Mark as Pending</VListItemTitle>
                  </VListItem>
                  <VListItem @click="updateStatus(item, 'Resolved')">
                    <VListItemTitle>Mark as Resolved</VListItemTitle>
                  </VListItem>
                  <VListItem @click="updateStatus(item, 'Rejected')">
                    <VListItemTitle>Mark as Rejected</VListItemTitle>
                  </VListItem>
                  <VDivider class="my-1" />
                  <VListItem @click="deleteQuery(item.id)">
                    <VListItemTitle>Delete Query</VListItemTitle>
                  </VListItem>
                </VList>
              </VMenu>
            </td>
          </tr>
        </tbody>
      </VTable>
    </VCardText>
  </VCard>

  <VDialog v-model="dialogVisible" max-width="500px">
    <VCard>
      <VCardTitle>Query Details</VCardTitle>
      <VCardText v-if="selectedQuery">
        <p><strong>From:</strong> {{ selectedQuery.from }}</p>
        <p><strong>Department:</strong> {{ selectedQuery.department }}</p>
        <p><strong>Subject:</strong> {{ selectedQuery.subject }}</p>
        <p><strong>Date:</strong> {{ selectedQuery.date }}</p>
        <p><strong>Status:</strong> <VChip :color="selectedQuery.status === 'Pending' ? 'warning' : selectedQuery.status === 'Resolved' ? 'success' : 'error'">{{ selectedQuery.status }}</VChip></p>
        <VDivider class="my-3" />
        <p><strong>Details:</strong> {{ selectedQuery.details }}</p>
      </VCardText>
      <VCardActions>
        <VSpacer />
        <VBtn color="primary" @click="dialogVisible = false">Close</VBtn>
      </VCardActions>
    </VCard>
  </VDialog>
</template>
