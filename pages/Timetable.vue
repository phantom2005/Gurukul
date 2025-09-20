<template>
  <v-container>
    <v-card class="pa-6 rounded-xl elevation-3">
      <v-card-title class="text-h5 font-weight-bold mb-2">
        📅 Class Timetable
      </v-card-title>
      <v-divider class="mb-6"></v-divider>

      <!-- Branch & Section -->
      <v-row class="mb-4">
        <v-col cols="12" md="6">
          <v-select
            v-model="form.branch"
            :items="branches"
            label="Select Branch"
            density="comfortable"
            outlined
            class="rounded-lg"
          />
        </v-col>
        <v-col cols="12" md="6">
          <v-select
            v-model="form.section"
            :items="sections"
            label="Select Section"
            density="comfortable"
            outlined
            class="rounded-lg"
            :disabled="!form.branch"
          />
        </v-col>
      </v-row>

      <!-- Editable Time Slots -->
      <v-card flat class="pa-3 mb-4 rounded-lg bg-blue-lighten-5">
        <div class="d-flex flex-wrap align-center">
          <span class="mr-3 font-weight-medium">🕒 Time Slots:</span>
          <v-chip
            v-for="(slot, i) in timeSlots"
            :key="i"
            class="ma-1 px-2 rounded-lg"
            color="indigo lighten-4"
            label
            close
            @click:close="removeSlot(i)"
          >
            <v-text-field
              v-model="timeSlots[i]"
              density="compact"
              hide-details
              solo
              flat
              class="time-slot-input"
            />
          </v-chip>
          <v-btn small color="primary" variant="tonal" class="ml-2" @click="addSlot">
            + Add Period
          </v-btn>
        </div>
      </v-card>

      <!-- Timetable Grid -->
      <div class="overflow-x-auto">
        <v-table class="rounded-lg elevation-1">
          <thead class="bg-grey-lighten-3">
            <tr>
              <th class="text-left font-weight-bold sticky-col">Day / Time</th>
              <th
                v-for="(slot, i) in timeSlots"
                :key="i"
                class="text-center font-weight-bold"
              >
                {{ slot }}
              </th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="day in days" :key="day">
              <td class="font-weight-medium sticky-col bg-grey-lighten-4">
                {{ day }}
              </td>
              <td
                v-for="slot in timeSlots"
                :key="slot"
                class="pa-2 hover-cell"
              >
                <v-text-field
                  v-model="form.timetable[day][slot]"
                  density="comfortable"
                  variant="outlined"
                  hide-details
                  placeholder="Subject"
                  class="rounded-lg"
                />
              </td>
            </tr>
          </tbody>
        </v-table>
      </div>

      <!-- Save -->
      <div class="text-center mt-6">
        <v-btn color="success" size="large" class="px-6 rounded-lg" @click="saveTimetable">
          💾 Save Timetable
        </v-btn>
      </div>
    </v-card>
  </v-container>
</template>

<script setup>
import { ref } from "vue";

const form = ref({
  branch: "",
  section: "",
  timetable: {}
});

const branches = ["CSE-AI", "CSE-AIML"];
const sections = ["A", "B", "C"];

const days = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday"];

const timeSlots = ref(["9:10-10:00", "10:00-10:50", "10:50-11:40", "11:40-12:30"]);

days.forEach(day => {
  form.value.timetable[day] = {};
  timeSlots.value.forEach(slot => {
    form.value.timetable[day][slot] = "";
  });
});

function addSlot() {
  const newSlot = `New Slot ${timeSlots.value.length + 1}`;
  timeSlots.value.push(newSlot);
  days.forEach(day => {
    form.value.timetable[day][newSlot] = "";
  });
}

function removeSlot(i) {
  const slot = timeSlots.value[i];
  timeSlots.value.splice(i, 1);
  days.forEach(day => {
    delete form.value.timetable[day][slot];
  });
}

function saveTimetable() {
  console.log("Timetable saved:", JSON.stringify(form.value, null, 2));
  alert(`Timetable saved for ${form.value.branch}-${form.value.section}`);
}
</script>

<style scoped>
/* stylelint-disable */

.time-slot-input {
  max-width: 120px;
}
.sticky-col {
  position: sticky;
  left: 0;
  z-index: 2;
}
.hover-cell:hover {
  background-color: #f0f4ff;
  transition: background 0.2s ease-in-out;
}

/* stylelint-enable */
</style>
