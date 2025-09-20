<script setup>
import { ref } from 'vue'

const professorQueries = ref([
  { id: 1, subject: 'Lab Equipment Purchase Request', from: 'Dr. Alan Turing', department: 'Computer Science', date: '2025-09-02', status: 'Pending', details: 'Requesting budget approval for new server equipment for the Computer Science lab.' },
  { id: 2, subject: 'Academic Conference Funding', from: 'Dr. Grace Hopper', department: 'Physics', date: '2025-08-30', status: 'Resolved', details: 'Seeking approval to attend and present at the International AI Conference in October.' },
  { id: 3, subject: 'Classroom Availability', from: 'Dr. Charles Babbage', department: 'Mathematics', date: '2025-08-26', status: 'Rejected', details: 'The usual lecture hall is unavailable on Tuesday mornings. Need to book an alternative room.' },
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
  const index = professorQueries.value.findIndex(q => q.id === itemId)
  if (index !== -1) {
    professorQueries.value.splice(index, 1)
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
      Professor Queries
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
          <tr v-for="item in professorQueries" :key="item.id">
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
