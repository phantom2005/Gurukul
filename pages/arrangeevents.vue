<template>
  <v-container class="my-8">
    <v-card class="pa-6 rounded-xl">
      <v-card-title class="text-h4 font-weight-bold mb-4 text-center">
        <v-icon large left>mdi-calendar-plus</v-icon>
        Event Management
      </v-card-title>
      <v-divider class="mb-6"></v-divider>

      <v-form @submit.prevent="kickoffEvent">
        <v-card-text>
          <div class="text-h6 font-weight-bold mb-4">Event Details</div>
          <v-row>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="eventForm.eventName"
                label="Event Name"
                outlined
                required
              ></v-text-field>
            </v-col>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="eventForm.location"
                label="Location"
                outlined
                required
              ></v-text-field>
            </v-col>
          </v-row>
          <v-row>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="eventForm.eventDate"
                label="Date"
                type="date"
                outlined
                required
              ></v-text-field>
            </v-col>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="eventForm.eventTime"
                label="Time"
                type="time"
                outlined
                required
              ></v-text-field>
            </v-col>
          </v-row>
          <v-textarea
            v-model="eventForm.description"
            label="Event Description"
            rows="4"
            outlined
            required
          ></v-textarea>
          
          <v-file-input
            v-model="eventForm.posterFile"
            label="Upload Event Poster"
            accept="image/png, image/jpeg, image/bmp"
            prepend-icon="mdi-camera"
            outlined
            clearable
            show-size
          ></v-file-input>
          
          <div v-if="posterPreviewUrl" class="my-4 text-center">
            <div class="font-weight-bold mb-2">Poster Preview</div>
            <v-img :src="posterPreviewUrl" max-height="300" contain></v-img>
          </div>

        </v-card-text>
        <v-divider class="my-6"></v-divider>

        <v-card-text>
          <div class="text-h6 font-weight-bold mb-4">Select Organizers</div>
          <div class="text-subtitle-1 mb-4">
            Select students or professors from the list below to make them event organizers.
          </div>
          <v-table>
            <thead>
              <tr>
                <th class="text-left">
                  <v-checkbox
                    v-model="allSelected"
                    label="Select All"
                    @change="toggleAll"
                    hide-details
                  ></v-checkbox>
                </th>
                <th class="text-left">Name</th>
                <th class="text-left">Role</th>
                <th class="text-left">ID</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="user in users" :key="user.id">
                <td>
                  <v-checkbox
                    v-model="selectedOrganizers"
                    :value="user.id"
                    hide-details
                  ></v-checkbox>
                </td>
                <td>{{ user.name }}</td>
                <td>{{ user.role }}</td>
                <td>{{ user.id }}</td>
              </tr>
            </tbody>
          </v-table>
        </v-card-text>
        <v-divider class="my-6"></v-divider>

        <v-card-actions class="d-flex justify-end">
          <v-btn
            color="red"
            variant="outlined"
            class="mr-4"
            large
            @click="resetForm"
          >
            Reset
          </v-btn>
          <v-btn
            type="submit"
            color="primary"
            class="px-8"
            large
          >
            Kickoff Event
          </v-btn>
        </v-card-actions>
      </v-form>
    </v-card>

    <v-card class="pa-6 mt-8 rounded-xl">
      <v-card-title class="text-h6 font-weight-bold mb-4">
        Live Events
      </v-card-title>
      <v-divider class="mb-4"></v-divider>

      <div v-if="events.length === 0" class="text-center text-grey-darken-2">
        No events have been created yet.
      </div>

      <v-row v-else>
        <v-col
          v-for="(event, index) in events"
          :key="index"
          cols="12"
          md="6"
          lg="4"
        >
          <v-card class="rounded-xl pa-4" outlined>
            <v-img v-if="event.posterUrl" :src="event.posterUrl" aspect-ratio="1.7" class="rounded-lg mb-4"></v-img>
            <div class="text-subtitle-1 font-weight-bold">{{ event.eventName }}</div>
            <div class="text-caption text-grey-darken-1">{{ event.eventDate }} at {{ event.eventTime }}</div>
            <v-divider class="my-2"></v-divider>
            <div class="text-body-2">{{ event.description }}</div>
            <v-chip-group class="mt-2">
              <v-chip
                v-for="organizer in event.organizers"
                :key="organizer.id"
                color="blue"
                label
                variant="flat"
              >
                {{ organizer.name }}
              </v-chip>
            </v-chip-group>
            
            <v-card-actions class="pt-4 d-flex justify-space-between">
              <v-btn
                :href="event.whatsappLink"
                target="_blank"
                color="green"
                small
                text
                class="font-weight-bold"
              >
                Share on WhatsApp
              </v-btn>
              <v-btn icon color="red" @click="deleteEvent(index)">
                <v-icon>mdi-delete</v-icon>
              </v-btn>
            </v-card-actions>
          </v-card>
        </v-col>
      </v-row>
    </v-card>

    <v-snackbar
      v-model="snackbar.show"
      :color="snackbar.color"
      :timeout="snackbar.timeout"
    >
      {{ snackbar.message }}
      <template v-slot:action="{ attrs }">
        <v-btn
          color="white"
          text
          v-bind="attrs"
          @click="snackbar.show = false"
        >
          Close
        </v-btn>
      </template>
    </v-snackbar>
  </v-container>
</template>

<script setup>
import { ref, reactive, computed, onMounted, watch } from 'vue';

// Reactive state for the form
const eventForm = reactive({
  eventName: '',
  description: '',
  eventDate: '',
  eventTime: '',
  location: '',
  posterFile: null,
});

// Poster Preview URL
const posterPreviewUrl = ref(null);

// Watch for changes in the poster file and create a preview URL
watch(() => eventForm.posterFile, (newFile) => {
  if (newFile) {
    posterPreviewUrl.value = URL.createObjectURL(newFile);
  } else {
    posterPreviewUrl.value = null;
  }
});

// Mock data for students and professors
const users = ref([
  { id: 'S101', name: 'Alok Kumar', role: 'Student' },
  { id: 'S102', name: 'Priya Sharma', role: 'Student' },
  { id: 'S103', name: 'Rajiv Mehta', role: 'Student' },
  { id: 'P201', name: 'Dr. Neha Singh', role: 'Professor' },
  { id: 'P202', name: 'Dr. Sameer Khan', role: 'Professor' },
  { id: 'P203', name: 'Dr. Kavita Desai', role: 'Professor' },
]);

// State for organizer selection
const selectedOrganizers = ref([]);
const allSelected = computed({
  get: () => selectedOrganizers.value.length === users.value.length,
  set: (value) => {
    if (value) {
      selectedOrganizers.value = users.value.map(user => user.id);
    } else {
      selectedOrganizers.value = [];
    }
  }
});

function toggleAll() {
  // The computed property's setter handles the logic, this is just for clarity.
}

// Reactive state for kicked-off events
const events = ref([]);

// Snackbar state
const snackbar = reactive({
  show: false,
  message: '',
  color: 'success',
  timeout: 3000,
});

// Function to reset the form
function resetForm() {
  eventForm.eventName = '';
  eventForm.description = '';
  eventForm.eventDate = '';
  eventForm.eventTime = '';
  eventForm.location = '';
  eventForm.posterFile = null;
  selectedOrganizers.value = [];
}

// Function to handle event kickoff
function kickoffEvent() {
  if (!eventForm.eventName || !eventForm.eventDate || !eventForm.eventTime || !eventForm.location || !eventForm.description) {
    showSnackbar('Please fill in all required event details.', 'error');
    return;
  }
  
  if (selectedOrganizers.value.length === 0) {
    showSnackbar('Please select at least one organizer.', 'error');
    return;
  }

  // Find the selected organizers' full data from the users list
  const organizers = users.value.filter(user => selectedOrganizers.value.includes(user.id));
  
  // Create a new event object
  const newEvent = {
    ...eventForm,
    organizers,
    // Store poster URL or a default value
    posterUrl: posterPreviewUrl.value || 'https://via.placeholder.com/300x200.png?text=Event+Poster',
    // This is a simulated link. In a real app, this would be generated by a backend.
    whatsappLink: `https://wa.me/?text=📢 Event Alert! %0A%0A*${encodeURIComponent(eventForm.eventName)}*%0A_Date: ${eventForm.eventDate}_%0A_Time: ${eventForm.eventTime}_%0A_Location: ${encodeURIComponent(eventForm.location)}_%0A%0A*Description:*%0A${encodeURIComponent(eventForm.description)}%0A%0A*Organizers:*%0A${organizers.map(o => o.name).join(', ')}%0A%0AJoin us!`,
  };

  // Add the new event to the list
  events.value.push(newEvent);

  // Save the events to local storage for persistence
  saveEventsToLocalStorage();
  
  // Reset the form for the next entry
  resetForm();

  showSnackbar(`Event "${newEvent.eventName}" has been successfully created.`, 'success');
}

// Function to delete an event
function deleteEvent(index) {
  // Remove the event at the specified index
  events.value.splice(index, 1);
  
  // Save the updated list to local storage
  saveEventsToLocalStorage();
  
  // Show a success message
  showSnackbar('Event deleted successfully!', 'success');
}

// Function to save events to local storage
function saveEventsToLocalStorage() {
  localStorage.setItem('kickedOffEvents', JSON.stringify(events.value));
}

// Function to load events from local storage on component mount
onMounted(() => {
  const savedEvents = localStorage.getItem('kickedOffEvents');
  if (savedEvents) {
    events.value = JSON.parse(savedEvents);
  }
});

// Utility function to show a snackbar message
function showSnackbar(message, color = 'success') {
  snackbar.message = message;
  snackbar.color = color;
  snackbar.show = true;
}
</script>
