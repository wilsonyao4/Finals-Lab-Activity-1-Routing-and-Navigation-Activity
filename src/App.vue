<template>
  <div id="app">
    <header>
      <nav>
        <div class="brand">VueJS</div>
        <div class="links">
          <router-link to="/">Home</router-link>
          <router-link to="/blog">Blog</router-link>
          <router-link to="/services">Services</router-link>
          <router-link to="/contact">Contact</router-link>
        </div>
      </nav>
    </header>

    <main>
      <router-view />
    </main>

    <footer>
      <p>© 2025 My Vue App</p>
    </footer>
  </div>
</template>

<script>
export default { name: 'App' };
</script>

<style>
body,
html {
  margin: 0;
  padding: 0;
}

#app {
  font-family: Arial, sans-serif;
  color: #333;
  margin: 0;
  padding: 0;
}

header {
  width: 100%;
  background: #007bff;
  padding: 1rem 3rem;
  box-sizing: border-box;
}

nav {
  display: flex;
  align-items: center;
  width: 100%;
}

.brand {
  font-size: 1.3rem;
  font-weight: bold;
  color: white;
}

.links {
  margin-left: auto;
  display: flex;
  padding-right: 1rem;
}

.links a {
  margin-left: 1.5rem;
  text-decoration: none;
  color: white;
  font-weight: bold;
}

.links a.router-link-exact-active {
  border-bottom: 2px solid white;
}

main {
  padding: 2rem;
  max-width: 900px;
  margin: auto;
}

footer {
  margin-top: 2rem;
  text-align: center;
  font-size: 0.9rem;
  color: gray;
}
</style>
