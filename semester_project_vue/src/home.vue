<template>
  <div class="home">
    <header>
      <h1>Tina Hempel — Web Developer</h1>
      <p class="tagline">
        Methodical. Resilient. Precision-driven. I build clean, spec-driven applications with a passion for problem-solving.
      </p>
    </header>

    <section class="profile">
      <img src="@/assets/tina-profile.jpg" alt="Tina Hempel" class="profile-img" />
      <div class="bio">
        <h2>About Me</h2>
        <p>
          I specialize in Java constructor logic, Flask project setup, and SQL schema troubleshooting. I thrive in structured environments and love refining code until it’s perfect.
        </p>
        <ul>
          <li>Java: Constructor logic, wrapper classes, output formatting</li>
          <li>Flask: Project structure, database integration</li>
          <li>SQL: Identity insert, schema verification, advanced queries</li>
        </ul>
      </div>
    </section>
  </div>
</template>

<style scoped>
.home {
  background-color: #f5f5f5;
  color: #333;
  padding: 2rem;
  font-family: Avenir, Helvetica, Arial, sans-serif;
}
header {
  text-align: center;
  margin-bottom: 2rem;
}
.tagline {
  font-size: 1.2rem;
  color: #6a7ba2;
}
.profile {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
  justify-content: center;
  align-items: flex-start;
}
.profile-img {
  width: 250px;
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}
.bio {
  max-width: 600px;
  background-color: #fff;
  padding: 1.5rem;
  border-radius: 8px;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}
.bio h2 {
  color: #6a7ba2;
}
</style>