<template>
  <v-container>
    <v-card class="pa-6" outlined>
      <v-card-title class="text-h5 font-weight-bold">
        Suspension Management
      </v-card-title>
      <v-divider class="mb-6"></v-divider>

      <v-form @submit.prevent="submitSuspension">
        <v-row>
          <v-col cols="12" md="6">
            <v-select
              v-model="form.role"
              :items="roles"
              label="Select Role"
              outlined
              required
            ></v-select>
          </v-col>
          <v-col cols="12" md="6">
            <v-text-field
              v-model="form.personId"
              label="Enter Student/Professor ID"
              outlined
              required
            ></v-text-field>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12" md="6">
            <v-text-field
              v-model="form.startDate"
              label="Start Date"
              type="date"
              outlined
            ></v-text-field>
          </v-col>
          <v-col cols="12" md="6">
            <v-text-field
              v-model="form.endDate"
              label="End Date"
              type="date"
              outlined
            ></v-text-field>
          </v-col>
        </v-row>

        <v-row>
          <v-col cols="12">
            <v-textarea
              v-model="form.remark"
              label="Reason / Remark"
              rows="4"
              outlined
              required
            ></v-textarea>
          </v-col>
        </v-row>

        <v-row class="mt-4">
          <v-col cols="12" class="d-flex justify-end">
            <v-btn type="submit" color="red" class="mr-3" large>
              Suspend
            </v-btn>
            <v-btn color="grey" variant="outlined" large @click="resetForm">
              Reset
            </v-btn>
          </v-col>
        </v-row>
      </v-form>
    </v-card>

    <v-card class="mt-8 pa-6" outlined>
      <v-card-title class="text-h6 font-weight-bold">
        Suspension History
      </v-card-title>
      <v-divider class="mb-4"></v-divider>

      <v-table>
        <thead>
          <tr>
            <th class="text-left">Role</th>
            <th class="text-left">Name (ID)</th>
            <th class="text-left">Start Date</th>
            <th class="text-left">End Date</th>
            <th class="text-left">Remark</th>
            <th class="text-left">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="user in suspendedUsers" :key="user.id">
            <td>{{ user.role }}</td>
            <td>{{ user.name }} ({{ user.id }})</td>
            <td>{{ user.suspensionDetails.startDate }}</td>
            <td>{{ user.suspensionDetails.endDate }}</td>
            <td>{{ user.suspensionDetails.remark }}</td>
            <td>
              <v-btn small color="green" @click="cancelSuspension(user)">
                Unsuspend
              </v-btn>
            </td>
          </tr>
        </tbody>
      </v-table>
    </v-card>
  </v-container>
</template>

<script setup>
import { reactive, ref, computed } from "vue";

// Roles for the select dropdown
const roles = ["Student", "Professor"];

// Simulates a list of all users. In a real-world app, this data would come from an API.
// Using `reactive` for the users array to ensure deep reactivity for nested objects.
const users = reactive([
  { id: "S101", name: "Alice Smith", role: "Student", isSuspended: false, suspensionDetails: null },
  { id: "P202", name: "Bob Johnson", role: "Professor", isSuspended: false, suspensionDetails: null },
  { id: "S103", name: "Charlie Brown", role: "Student", isSuspended: false, suspensionDetails: null },
]);

// Form state using `ref`
const form = ref({
  role: "",
  personId: "",
  startDate: "",
  endDate: "",
  remark: ""
});

// A computed property to get only the users who are currently suspended
const suspendedUsers = computed(() => users.filter(user => user.isSuspended));

/**
 * Submits the suspension form.
 * Finds the user by ID and updates their `isSuspended` status and details.
 */
function submitSuspension() {
  const userToSuspend = users.find(
    user => user.id === form.value.personId && user.role === form.value.role
  );

  if (userToSuspend) {
    userToSuspend.isSuspended = true;
    userToSuspend.suspensionDetails = {
      startDate: form.value.startDate,
      endDate: form.value.endDate,
      remark: form.value.remark
    };
    alert(`Suspended ${userToSuspend.name} successfully!`);
    resetForm();
  } else {
    alert("User not found. Please check the ID and role.");
  }
}

/**
 * Cancels a suspension.
 * Finds the user and sets their `isSuspended` status back to false.
 */
function cancelSuspension(user) {
  user.isSuspended = false;
  user.suspensionDetails = null;
  alert(`Suspension for ${user.name} has been canceled.`);
}

/**
 * Resets the suspension form to its initial state.
 */
function resetForm() {
  form.value = {
    role: "",
    personId: "",
    startDate: "",
    endDate: "",
    remark: ""
  };
}
</script>

<style scoped>
/* You can add custom styles here if needed */
</style>
