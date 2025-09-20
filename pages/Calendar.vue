<template>
  <v-container>
    <v-card class="pa-6 rounded-xl">
      <v-card-title class="text-h4 font-weight-bold d-flex justify-space-between align-center mb-4">
        <v-btn icon @click="changeMonth(-1)">
          <v-icon>mdi-chevron-left</v-icon>
        </v-btn>
        <span>{{ currentMonthName }} {{ currentYear }}</span>
        <v-btn icon @click="changeMonth(1)">
          <v-icon>mdi-chevron-right</v-icon>
        </v-btn>
      </v-card-title>
      <v-divider></v-divider>

      <v-row no-gutters class="mt-4 text-center text-subtitle-1 font-weight-bold">
        <v-col v-for="day in daysOfWeek" :key="day" class="py-2">
          {{ day }}
        </v-col>
      </v-row>
      
      <v-row no-gutters>
        <v-col 
          v-for="day in calendarDays" 
          :key="day.date" 
          cols="auto" 
          class="calendar-day"
        >
          <div 
            class="pa-2 ma-1 rounded-lg" 
            :class="{'calendar-day-active': day.isCurrentMonth, 'calendar-today': day.isToday}"
          >
            <div class="text-caption font-weight-bold text-right">
              {{ day.date }}
            </div>
            
            <div 
              v-for="event in getEventsForDay(day.fullDate)" 
              :key="event.id"
              class="event-chip text-truncate text-white px-2 py-1 my-1 rounded-sm"
              :class="{'bg-red': event.isOverdue}"
              @click="openEventDialog(event)"
            >
              {{ event.name }}
            </div>
            
            <v-btn 
              class="add-event-btn" 
              icon 
              small 
              @click="openEventDialog({ date: day.fullDate })"
            >
              <v-icon>mdi-plus</v-icon>
            </v-btn>
          </div>
        </v-col>
      </v-row>
    </v-card>
    
    <v-dialog v-model="eventDialog" max-width="500px">
      <v-card>
        <v-card-title class="text-h5 font-weight-bold">
          {{ isEditing ? 'Edit Event' : 'Add New Event' }}
        </v-card-title>
        <v-card-text>
          <v-form @submit.prevent="saveEvent">
            <v-text-field
              v-model="editedEvent.name"
              label="Event Title"
              outlined
              required
            ></v-text-field>
            <v-text-field
              v-model="editedEvent.date"
              label="Date"
              type="date"
              outlined
              required
            ></v-text-field>
            <v-text-field
              v-model="editedEvent.time"
              label="Time"
              type="time"
              outlined
              required
            ></v-text-field>
            <v-textarea
              v-model="editedEvent.description"
              label="Description (optional)"
              rows="3"
              outlined
            ></v-textarea>
          </v-form>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn color="red" text @click="deleteEvent" v-if="isEditing">Delete</v-btn>
          <v-btn color="grey" text @click="eventDialog = false">Cancel</v-btn>
          <v-btn color="primary" text @click="saveEvent">Save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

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
import { ref, reactive, computed, onMounted } from 'vue';

// Calendar State
const today = new Date();
const currentMonth = ref(today.getMonth());
const currentYear = ref(today.getFullYear());
const daysOfWeek = ['Sun', 'Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat'];
const monthNames = [
  'January', 'February', 'March', 'April', 'May', 'June',
  'July', 'August', 'September', 'October', 'November', 'December'
];

// Event Data
const events = ref([]);
const eventDialog = ref(false);
const editedEvent = ref({});
const isEditing = computed(() => !!editedEvent.value.id);

// Snackbar State
const snackbar = reactive({
  show: false,
  message: '',
  color: 'success',
  timeout: 5000,
});

// Computed properties for calendar display
const currentMonthName = computed(() => monthNames[currentMonth.value]);

const calendarDays = computed(() => {
  const daysInMonth = new Date(currentYear.value, currentMonth.value + 1, 0).getDate();
  const firstDayOfMonth = new Date(currentYear.value, currentMonth.value, 1).getDay();
  const prevMonthDays = new Date(currentYear.value, currentMonth.value, 0).getDate();
  const calendar = [];

  // Previous month's days
  for (let i = firstDayOfMonth - 1; i >= 0; i--) {
    calendar.push({
      date: prevMonthDays - i,
      fullDate: new Date(currentYear.value, currentMonth.value - 1, prevMonthDays - i).toISOString().split('T')[0],
      isCurrentMonth: false,
    });
  }

  // Current month's days
  for (let i = 1; i <= daysInMonth; i++) {
    const isToday = new Date().toISOString().split('T')[0] === new Date(currentYear.value, currentMonth.value, i).toISOString().split('T')[0];
    calendar.push({
      date: i,
      fullDate: new Date(currentYear.value, currentMonth.value, i).toISOString().split('T')[0],
      isCurrentMonth: true,
      isToday,
    });
  }

  // Next month's days (to fill the grid)
  const remainingDays = 42 - calendar.length;
  for (let i = 1; i <= remainingDays; i++) {
    calendar.push({
      date: i,
      fullDate: new Date(currentYear.value, currentMonth.value + 1, i).toISOString().split('T')[0],
      isCurrentMonth: false,
    });
  }
  return calendar;
});

// Functions
function changeMonth(delta) {
  const newDate = new Date(currentYear.value, currentMonth.value + delta, 1);
  currentMonth.value = newDate.getMonth();
  currentYear.value = newDate.getFullYear();
}

function getEventsForDay(fullDate) {
  return events.value.filter(event => {
    const eventDate = new Date(event.date + 'T00:00:00.000Z');
    const dayDate = new Date(fullDate + 'T00:00:00.000Z');
    return eventDate.getTime() === dayDate.getTime();
  });
}

function openEventDialog(event) {
  if (event.id) {
    editedEvent.value = { ...event };
  } else {
    editedEvent.value = {
      id: null,
      name: '',
      date: event.date,
      time: '09:00',
      description: '',
    };
  }
  eventDialog.value = true;
}

function saveEvent() {
  if (!editedEvent.value.name || !editedEvent.value.date || !editedEvent.value.time) {
    showSnackbar('Please fill in all required fields.', 'error');
    return;
  }

  if (isEditing.value) {
    const index = events.value.findIndex(e => e.id === editedEvent.value.id);
    if (index !== -1) {
      events.value.splice(index, 1, { ...editedEvent.value });
    }
    showSnackbar('Event updated successfully!', 'success');
  } else {
    const newEvent = { ...editedEvent.value, id: Date.now() };
    events.value.push(newEvent);
    showSnackbar('Event added successfully!', 'success');
  }
  
  saveEventsToLocalStorage();
  eventDialog.value = false;
}

function deleteEvent() {
  events.value = events.value.filter(e => e.id !== editedEvent.value.id);
  saveEventsToLocalStorage();
  eventDialog.value = false;
  showSnackbar('Event deleted successfully!', 'success');
}

function saveEventsToLocalStorage() {
  localStorage.setItem('userEvents', JSON.stringify(events.value));
}

function loadEventsFromLocalStorage() {
  const savedEvents = localStorage.getItem('userEvents');
  if (savedEvents) {
    events.value = JSON.parse(savedEvents);
  }
}

function checkAndShowAlarms() {
  const now = new Date();
  events.value.forEach(event => {
    const eventDateTime = new Date(`${event.date}T${event.time}`);
    const timeDifference = eventDateTime.getTime() - now.getTime();
    
    // Simple alarm logic: check for events within the next minute
    if (timeDifference > 0 && timeDifference <= 60000 && !event.alarmShown) {
      showSnackbar(`Reminder: "${event.name}" is starting soon!`, 'warning');
      // Mark as alarm shown to prevent repeated alarms
      event.alarmShown = true;
      saveEventsToLocalStorage();
    }
  });
}

function showSnackbar(message, color = 'success') {
  snackbar.message = message;
  snackbar.color = color;
  snackbar.show = true;
}

onMounted(() => {
  loadEventsFromLocalStorage();
  // Set up a periodic check for upcoming events
  setInterval(checkAndShowAlarms, 60000); // Check every minute
});
</script>

<style scoped>
.calendar-day {
  width: calc(100% / 7);
  height: 120px;
  border: 1px solid #e0e0e0;
  box-sizing: border-box;
  position: relative;
  transition: all 0.2s ease-in-out;
}

.calendar-day:hover {
  background-color: #f5f5f5;
  cursor: pointer;
}

.calendar-day-active {
  background-color: #ffffff;
}

.calendar-today {
  background-color: #e3f2fd !important;
  border: 2px solid #2196F3 !important;
}

.event-chip {
  font-size: 0.75rem;
  background-color: #1976D2;
  cursor: pointer;
  max-width: 100%;
}

.bg-red {
  background-color: #EF5350 !important;
}

.add-event-btn {
  position: absolute;
  bottom: 5px;
  right: 5px;
  opacity: 0;
  transition: opacity 0.2s;
}

.calendar-day:hover .add-event-btn {
  opacity: 1;
}
</style>
