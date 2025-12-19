<template>
  <v-row
    no-gutters
    class="text-center mt-10">
    <v-col
      cols="12"
      class="mb-6">
      <p class="party-details-header">Party Details</p>
    </v-col>

    <v-col
      cols="12"
      class="d-flex flex-column justify-center align-center">
      <div class="d-flex justify-center align-center date-section-container">
        <div class="house-circle mr-8">
          <v-icon
            icon="mdi-calendar-month"
            color="white"
            size="60" />
        </div>

        <div class="d-flex flex-column text-center date-text-block">
          <p class="date-text-month">December</p>
          <p class="date-text-year">2025</p>
          <p class="date-text-day-of-week">Saturday</p>
        </div>

        <div class="day-circle ml-8">
          <p class="day-number">27</p>
        </div>
      </div>

      <p class="time-text mt-4">12:30 O'CLOCK IN THE AFTERNOON</p>
    </v-col>

    <v-col
      cols="12"
      class="mt-12">
      <p class="section-header-script">Ceremony</p>
      <div class="location-map-wrapper">
        <v-img
          src="/images/baptism-day-church.png"
          alt="Ceremony Map"
          class="mt-4"
          style="max-width: 200px; margin: 0 auto" />

        <p class="location-name-bold">ST. PETER PARISH OF SHRINE</p>
        <p class="location-details-regular">Commonwealth Ave.</p>
        <p class="location-details-regular">Quezon City</p>
      </div>
    </v-col>

    <v-col
      cols="12"
      class="mt-12">
      <p class="section-header-script reception-color">Reception</p>
      <div class="location-map-wrapper">
        <v-img
          src="/images/reception-house.png"
          alt="Reception Map"
          class="mt-4"
          style="max-width: 200px; margin: 0 auto" />

        <p class="location-name-bold">ABRIS</p>
        <p class="location-name-bold">COVERED COURT</p>
        <p class="location-details-regular">COMMONWEALTH</p>
        <p class="location-details-regular">QUEZON CITY</p>
      </div>
    </v-col>

    <v-col
      cols="12"
      class="mt-4">
      <div class="d-flex justify-center">
        <v-img
          src="/images/dazzle10.png"
          alt="Baby Dazzle Ywain"
          style="width: 120%; max-width: 600px; border-radius: 10px" />
      </div>
    </v-col>
  </v-row>

  <v-row
    no-gutters
    class="text-center mt-10">
    <v-col
      cols="12"
      class="mb-6">
      <p class="party-details-header">God Parents</p>
    </v-col>

    <v-col
      cols="12"
      class="d-flex justify-center">
      <v-col
        cols="6"
        class="text-right pa-2">
        <p class="god-parent-role">NINANGS</p>
        <p class="god-parent-ninang">Diana Ruth Dimaano</p>
        <p class="god-parent-ninang">Jamaica Japitan</p>
        <p class="god-parent-ninang">Mariel Mengote</p>
        <p class="god-parent-ninang">Rem Gregorio</p>
        <p class="god-parent-ninang">Ysa Indong</p>
        <p class="god-parent-ninang">Camille Pequiro</p>
        <p class="god-parent-ninang">Dessiree Viray</p>
        <p class="god-parent-ninang">Angelica Mallion</p>
        <p class="god-parent-ninang">Dimple Alegria</p>
        <p class="god-parent-ninang">Irish Ugalino</p>
        <p class="god-parent-ninang">Hazel Hernandez</p>
        <p class="god-parent-ninang">Abbie Belenia</p>
        <p class="god-parent-ninang">Stephanie Galera</p>
        <p class="god-parent-ninang">Denise Galarpez</p>
        <p class="god-parent-ninang">Kirsten Manibog</p>
        <p class="god-parent-ninang">Jeru Arenos</p>
        <p class="god-parent-ninang">Pau Caneo</p>
      </v-col>

      <v-col
        cols="6"
        class="text-left pa-2">
        <p class="god-parent-role">NINONGS</p>
        <p class="god-parent-ninong">Renz Ceballo</p>
        <p class="god-parent-ninong">Luise De Mesa</p>
        <p class="god-parent-ninong">Lienel Judilla</p>
        <p class="god-parent-ninong">Vhon Carlo Consinero</p>
        <p class="god-parent-ninong">ChristolinTan</p>
        <p class="god-parent-ninong">Jhong Idiongco</p>
        <p class="god-parent-ninong">Glenn Garcia</p>
        <p class="god-parent-ninong">Christian Escamilla</p>
        <p class="god-parent-ninong">Monchel Dadula</p>
        <p class="god-parent-ninong">Ric Ric Galanida</p>
        <p class="god-parent-ninong">Jr Sabar</p>
        <p class="god-parent-ninong">Jun Vitz</p>
      </v-col>
    </v-col>

    <v-col cols="12">
      <div class="d-flex justify-center">
        <v-img
          src="/images/dazzle5.png"
          alt="Baby Dazzle Ywain"
          style="width: 60%; max-width: 300px; border-radius: 10px" />
      </div>
    </v-col>

    <v-col
      cols="12"
      class="mt-10">
      <p class="dress-code-header">DRESS CODE</p>
      <div class="d-flex justify-center mt-4">
        <div class="dress-code-col mr-8">
          <p class="dress-code-subheader">GODPARENTS</p>
          <p class="dress-code-text">Wear WHITE casual attire.</p>
          <div class="color-swatch white-swatch mx-auto"></div>
        </div>

        <div class="dress-code-col ml-8">
          <p class="dress-code-subheader">GUESTS</p>
          <p class="dress-code-text">
            You may wear BLUE or BROWN casual attire.
          </p>
          <div class="d-flex justify-center">
            <div class="color-swatch blue-swatch mr-2"></div>
            <div class="color-swatch brown-swatch"></div>
          </div>
        </div>
      </div>
    </v-col>

    <v-col
      cols="12"
      class="mt-12">
      <p class="gift-ideas-header">GIFT IDEAS</p>
      <div class="d-flex justify-center mt-4 px-4">
        <p class="gift-ideas-text">
          Your prayers and presence is highly appreciated. If you were thinking
          of giving a gift, any will do.
        </p>
      </div>
    </v-col>
  </v-row>
</template>
<script setup></script>
<style scoped>
.party-details-header {
  font-family: 'Pacifico', cursive; /* Use a script font for the header */
  font-size: 4rem;
  font-weight: bold;
  color: #4682b4; /* Light blue color from the image */
  line-height: 1;
}

/* Date/Icon/Day Block Styling */
.date-section-container {
  /* Ensures the icon, text, and day are aligned horizontally */
  width: 100%; /* Use full width to center it within the column */
}

/* 1. House Icon Circle (New) */
.house-circle {
  background-color: #e0ac69; /* Tanned/light brown background */
  border-radius: 50%;
  width: 100px; /* Slightly larger circle for better visual balance */
  height: 100px;
  display: flex;
  justify-content: center;
  align-items: center;
}

/* 2. Date Text Block (Center) */
.date-text-block {
  /* This block contains MAY, 2024, SUNDAY */
  align-items: center; /* Center the text lines */
}

.date-text-month {
  font-family: 'Arial Black', sans-serif;
  font-size: 2rem; /* Increased size to match the image better */
  font-weight: 900;
  color: #a0522d;
  line-height: 1.1;
}

.date-text-year {
  font-family: 'Arial Black', sans-serif;
  font-size: 3rem; /* Increased size to match the image better */
  font-weight: 900;
  color: #a0522d;
  line-height: 0.9;
}

.date-text-day-of-week {
  font-family: 'Arial', sans-serif;
  font-size: 1.25rem; /* Increased size to match the image better */
  font-weight: 600;
  color: #4682b4;
  line-height: 1;
}

/* 3. Time Text (Below Center Block) */
.time-text {
  font-family: 'Arial', sans-serif;
  font-size: 1.2rem; /* Increased size to match the image better */
  font-weight: 600; /* Made slightly bolder to stand out */
  color: #a0522d;
  line-height: 1.5;
}

/* 4. Day Circle (Right) */
.day-circle {
  background-color: #e0ac69;
  border-radius: 50%;
  width: 100px; /* Matched size with the house-circle */
  height: 100px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.day-number {
  font-family: 'Arial Black', sans-serif;
  font-size: 3.5rem; /* Adjusted for the larger circle */
  font-weight: 900;
  color: white;
}

/* Ceremony/Reception Sections */
.section-header-script {
  font-family: 'Pacifico', cursive;
  font-size: 3rem;
  font-weight: bold;
  color: #a0522d;
  line-height: 1;
  margin-bottom: 0.5rem;
}

.reception-color {
  color: #c9884c;
}

.location-name-bold {
  font-family: 'Arial', sans-serif;
  font-size: 1rem;
  font-weight: 800;
  color: #4682b4;
  line-height: 1.2;
}

.location-details-regular {
  font-family: 'Arial', sans-serif;
  font-size: 0.9rem;
  font-weight: 400;
  color: #a0522d;
  line-height: 1.2;
}

/* God Parents Section Styles */
.god-parent-role {
  font-family: 'Arial', sans-serif;
  font-size: 1.2rem;
  font-weight: 900;
  color: #a0522d; /* Brownish color for the role header */
  margin-bottom: 0.5rem;
  line-height: 1;
}

.god-parent-ninang {
  font-family: 'Arial', sans-serif;
  font-size: 1.1rem;
  font-weight: 500;
  color: #4682b4; /* Blue color for the names */
  line-height: 1.5;
}

.god-parent-ninong {
  font-family: 'Arial', sans-serif;
  font-size: 1.1rem;
  font-weight: 500;
  color: #c9884c; /* Blue color for the names */
  line-height: 1.5;
}

/* DRESS CODE Section Styles */
.dress-code-header {
  font-family: 'Arial Black', sans-serif; /* Thick, blocky font for DRESS CODE */
  font-size: 2.5rem;
  font-weight: 900;
  color: #a0522d; /* Dark brown color */
  line-height: 1;
}

.dress-code-subheader {
  font-family: 'Arial Black', sans-serif; /* Thick, blocky font for GODPARENTS/GUESTS */
  font-size: 1.2rem;
  font-weight: 900;
  color: #a0522d;
  margin-bottom: 0.2rem;
}

.dress-code-text {
  font-family: 'Arial', sans-serif;
  font-size: 0.9rem;
  font-weight: 400;
  color: #a0522d;
  line-height: 1.4;
  max-width: 150px; /* Constrain width for column layout */
}

.dress-code-col {
  text-align: center;
  max-width: 45%;
}

.color-swatch {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  border: 1px solid #a0522d;
  display: inline-block;
  margin-top: 5px;
}

.white-swatch {
  background-color: white;
}

.blue-swatch {
  background-color: #4682b4; /* Light blue */
}

.brown-swatch {
  background-color: #e0ac69; /* Tanned/light brown */
}

/* GIFT IDEAS Section Styles */
.gift-ideas-header {
  font-family: 'Arial Black', sans-serif; /* Thick, blocky font for GIFT IDEAS */
  font-size: 2.5rem;
  font-weight: 900;
  color: #a0522d;
  line-height: 1;
}

.gift-ideas-text {
  font-family: 'Pacifico', cursive; /* Script font for the thank you message */
  font-size: 1.5rem;
  font-weight: 400;
  color: #a0522d;
  line-height: 1.5;
  max-width: 400px;
}
</style>
