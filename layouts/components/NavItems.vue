<script setup>
import VerticalNavSectionTitle from "@/@layouts/components/VerticalNavSectionTitle.vue";
import VerticalNavGroup from "@layouts/components/VerticalNavGroup.vue";
import VerticalNavLink from "@layouts/components/VerticalNavLink.vue";
</script>

<template>
  <!-- 👉 Dashboards -->
  <VerticalNavGroup
    :item="{
      title: 'Dashboards',

      badgeClass: 'bg-error',
      icon: 'bx-home-smile',
    }"
  >
    <VerticalNavLink
      :item="{
        title: 'Analytics',
        to: '/dashboard',
      }"
    />
    <VerticalNavLink
      :item="{
        title: 'Attendance',
        to: '/takeattendance',
      }"
    />
    <VerticalNavLink
      :item="{
        title: 'Reports',
        to: '/takeattendance',
      }"
    />
  </VerticalNavGroup>

  <!-- 👉 Front Pages -->
  <VerticalNavGroup
    :item="{
      title: 'Querys Pending',
      icon: 'bx-file',

      badgeClass: 'bg-light-primary text-primary',
    }"
  >
    <VerticalNavLink
      :item="{
        title: 'Students',
        to: '/StudentQueries',
        //href: 'https://demos.themeselection.com/Gurukul-vuetify-nuxtjs-admin-template/demo-1/front-pages/landing-page',
        target: '_blank',
      }"
    />
    <VerticalNavLink
      :item="{
        title: 'Class Representatives',
        to: '/CRQueries',
        //href: 'https://demos.themeselection.com/Gurukul-vuetify-nuxtjs-admin-template/demo-1/front-pages/pricing',
        target: '_blank',
      }"
    />
    <VerticalNavLink
      :item="{
        title: 'Professors',
        to: '/ProfessorQueries',
        // href: 'https://demos.themeselection.com/Gurukul-vuetify-nuxtjs-admin-template/demo-1/front-pages/payment',
        target: '_blank',
      }"
    />
  </VerticalNavGroup>


<VerticalNavGroup
    :item="{
      title: 'Schedule',

      badgeClass: 'bg-error',
   icon: 'bx-grid',
    }"
  >
    <VerticalNavLink
      :item="{
        title: 'Timetable',
        to: '/Timetable',
      }"
    />
    <VerticalNavLink
      :item="{
        title: 'Meetings',
        to: '/arrangemeetings',
      }"
    />
     <VerticalNavLink
      :item="{
        title: 'Events',
        to: '/arrangeevents',
      }"
    />
  </VerticalNavGroup>

 

 
  <VerticalNavLink
    :item="{
      title: 'Calendar',
      icon: 'bx-calendar',
 to: '/calendar',
      target: '_blank',

      badgeClass: 'bg-light-primary text-primary',
    }"
  />

 <VerticalNavLink
    :item="{
      title: 'Suspensions',
icon: 'bx-block', 
      to: '/suspensions',
      // to: '/calendar',
      target: '_blank',

      badgeClass: 'bg-light-primary text-primary',
    }"
  />


  <!-- 👉 Others
  <VerticalNavSectionTitle
    :item="{
      heading: 'Others',
    }"
  /> -->
  

  <VerticalNavLink
    :item="{
      title: 'Email',
      icon: 'bx-envelope',
      href: 'https://demos.themeselection.com/Gurukul-vuetify-nuxtjs-admin-template/demo-1/apps/email',
      target: '_blank',

      badgeClass: 'bg-light-primary text-primary',
    }"
  />

   <VerticalNavLink
    :item="{
      title: 'Login',
      icon: 'bx-log-in',
      to: '/login',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Register',
      icon: 'bx-user-plus',
      to: '/register',
    }"
  />
    <VerticalNavLink
    :item="{
      title: 'Raise Support',
      href: 'https://github.com/themeselection/Gurukul-vuetify-nuxtjs-admin-template-free/issues',
      icon: 'bx-phone',
      target: '_blank',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Account Settings',
      icon: 'bx-user',
      to: '/account-settings',
    }"
  />











  





































  

  <!-- 👉 User Interface -->
  <VerticalNavSectionTitle
    :item="{
      heading: 'User Interface',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Typography',
      icon: 'bx-text',
      to: '/typography',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Icons',
      icon: 'bx-package',
      to: '/icons',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Documentation',
      icon: 'bx-file',
      href: 'https://demos.themeselection.com/Gurukul-vuetify-vuejs-admin-template/documentation/',
      target: '_blank',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Cards',
      icon: 'bx-credit-card',
      to: '/cards',
    }"
  />
  <!-- 👉 Forms & Tables -->
  <VerticalNavSectionTitle
    :item="{
      heading: 'Forms & Tables',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Form Layouts',
      icon: 'bx-layout',
      to: '/form-layouts',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Form Validation',
      icon: 'bx-check-circle',
      href: 'https://demos.themeselection.com/Gurukul-vuetify-nuxtjs-admin-template/demo-1/forms/form-validation',
      target: '_blank',

      badgeClass: 'bg-light-primary text-primary',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Form Wizard',
      icon: 'bx-align-middle',
      href: 'https://demos.themeselection.com/Gurukul-vuetify-nuxtjs-admin-template/demo-1/forms/form-wizard-numbered',
      target: '_blank',

      badgeClass: 'bg-light-primary text-primary',
    }"
  />
  <VerticalNavLink
    :item="{
      title: 'Tables',
      icon: 'bx-table',
      to: '/tables',
    }"
  />
</template>

 <!-- 👉 Apps & Pages -->
  <!-- <VerticalNavSectionTitle
    :item="{
      heading: 'Apps & Pages',
    }"
  /> -->

  <!-- <VerticalNavLink
    :item="{
      title: 'Chat',
      icon: 'bx-chat',

      target: '_blank',

      badgeClass: 'bg-light-primary text-primary',
    }"
  /> -->
